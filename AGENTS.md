# Руководство для агентов — mybacup

Bash-скрипты резервного копирования дисков Linux/Windows и восстановления. Запускаются **только с LiveUSB Arch Linux**. Используют `partclone`, `sfdisk`, `gzip`.

## Скрипты

| Файл | Назначение |
|------|-----------|
| `omarchy_bacup.sh` | Omarchy (vfat+btrfs), root может быть в LUKS2, интерфейс whiptail |
| `arch_bacup.sh` | Arch (vfat+btrfs), whiptail, root без шифрования |
| `liveBacup.sh` | Linux, CLI-меню, интерактивный выбор диска и разделов |
| `bacup_win.sh` | Windows (vfat+ntfs×2), CLI-меню, разделы №1/№3/№4 |
| `easyBacup.sh` | Linux, упрощённая: №1 boot, №2 root (автоматически) |
| `easyBacWin.sh` | Windows, упрощённая: №1 boot, №2 system (автоматически) |
| `over.sh` | Шаблон скрипта восстановления (в бэкап генерируется своя копия) |
| `omarchy_bacup_help.txt` | Пользовательская инструкция (скриптами не используется, ссылка из README) |
| `sda.dump` | Артефакт — пример вывода sfdisk, скриптами не используется |
| `SESSION_NOTES.md` | Исторические заметки, могут быть устаревшими |

## Критические правила

- **Всё на русском** — комментарии, сообщения, коммиты.
- **Раскладка клавиатуры EN (US)** — скрипты ставят `setfont ter-v32b` (fallback `cybercafe-narrow`) для отображения кириллицы.
- **Требуется root** — каждый скрипт проверяет `$EUID -ne 0`.
- **Целевой диск не должен быть смонтирован.**
- **На хост-системе скрипты НЕ запускать** — они для LiveUSB и работают с реальными дисками (разрушительно). Проверка только `bash -n`/shellcheck или тестирование в ВМ.
- **Бэкап создаётся в текущей рабочей директории** (`bacdir="${prefix}$(date +%F-%H%M-%S)"` в CWD), а не рядом со скриптом — в LiveUSB скрипт запускают из точки монтирования внешнего диска.

## Ключевой подводный камень: over.sh вшит в каждый скрипт

`over.sh` в бэкапе **не берётся из файла `over.sh` в корне репозитория** — он вшит heredoc'ом (`<<'OVER_EOF'`) в функцию `create_restore_script()` **каждого** из шести скриптов бэкапа. Изменения логики восстановления вносить во все шесть heredoc'ов **и** в шаблон `over.sh` в корне, иначе они рассинхронизируются. Heredoc'и различаются: у `omarchy_bacup.sh` есть ветка LUKS, у `bacup_win.sh`/`easyBacWin.sh` — ntfs-разделы.

## Команды проверки

```bash
# Синтаксис всех скриптов
for s in *.sh; do bash -n "$s" && echo "OK: $s" || echo "ERROR: $s"; done

# ShellCheck
shellcheck -x -i SC1090 *.sh
```

Зависимости можно проверить только на LiveUSB (`command -v` по каждой утилите — см. `check_dependencies()` в каждом скрипте).

## Стиль кодирования

| Правило | Значение |
|---------|----------|
| Интерпретатор | `#!/bin/bash` |
| Strict mode | `set -euo pipefail` (CLI-скрипты); **только** `set -o pipefail` (whiptail: `arch_bacup.sh`, `omarchy_bacup.sh`) |
| Отступы | 4 пробела |
| Макс. длина строки | 80 символов (по возможности) |
| Именование | переменные snake_case, константы UPPER_CASE |

Структура файла: `shebang → заголовок → root check → глобальные переменные → check_dependencies() → функции → main() → main "$@"`.

## Зависимости (по `check_dependencies()`)

| Утилита | Где используется |
|---------|------------------|
| `partclone.vfat` | все 6 скриптов (boot-раздел) |
| `partclone.btrfs` | Linux-скрипты (arch, omarchy, liveBacup, easyBacup) |
| `partclone.ntfs` | `bacup_win.sh`, `easyBacWin.sh` |
| `partclone.dd` | только `omarchy_bacup.sh` (fallback для неизвестной ФС — побайтово) |
| `sfdisk`, `lsblk`, `gzip`/`zcat` | все |
| `whiptail` | только `arch_bacup.sh`, `omarchy_bacup.sh` |
| `cryptsetup`, `blkid` | только `omarchy_bacup.sh` |
| `setfont` | все (шрифт для кириллицы) |

## Схема бекапа

```
[префикс]YYYY-MM-DD-HHMM-SS/
├── sda.dump              # Таблица разделов (sfdisk -d)
├── sda1.pcl.gz           # boot (vfat)
├── sda2.pcl.gz           # root/system (btrfs/ntfs/др.)
├── sda2.luks-header.img  # Заголовок LUKS (только omarchy_bacup.sh при LUKS)
├── sda3.pcl.gz, sda4.pcl.gz  # ntfs (только bacup_win.sh)
├── readme.txt            # Описание, время, сжатие, метаданные
└── over.sh               # Скрипт восстановления (генерируется)
```

Степени сжатия gzip: `--fast`, `-6`, `--best` (`select_compression`/`screen_compression`).

### NVMe-префикс

Для NVMe-дисков разделы имеют префикс `p` (`nvme0n1p1`). Скрипты различают диски **только** через `[[ "$namedisk" =~ ^nvme ]]` (mmcblk не обрабатывается). При восстановлении `over.sh` переписывает строку `device:` в `sda.dump` при смене имени диска (NVMe ↔ SATA) — см. `old_is_nvme` в heredoc.

## Ключевые команды

```bash
# Таблица разделов
sfdisk -d "/dev/$namedisk" > "./$bacdir/sda.dump"

# Клонирование (backup)
partclone.vfat  -c -N -s "/dev/$boot_part" | gzip -c $compression > "./$bacdir/sda1.pcl.gz"
partclone.btrfs -c -N -s "/dev/$root_part" | gzip -c $compression > "./$bacdir/sda2.pcl.gz"
partclone.ntfs  -c -N -s "/dev/$ntfs_part" | gzip -c $compression > "./$bacdir/sda3.pcl.gz"

# LUKS (omarchy_bacup.sh): пароль подаётся через stdin ("-")
printf '%s' "$pass" | cryptsetup open "/dev/$root" omarchy_backup_root --type luks -
cryptsetup luksHeaderBackup "/dev/$root" --header-backup-file "./$bacdir/sda2.luks-header.img"

# Восстановление
zcat ./sda1.pcl.gz | partclone.vfat  -r -N -o /dev/$boot
zcat ./sda2.pcl.gz | partclone.btrfs -r -N -o /dev/$root_target
```

## Особенности omarchy_bacup.sh

- Поддерживает root на `btrfs` внутри `LUKS2` (типичный layout Omarchy).
- `detect_root_source()`: если `FSTYPE=crypto_LUKS` — предлагает уже открытый `/dev/mapper/*`, иначе `unlock_luks_partition()` запрашивает пароль и открывает контейнер.
- Образ root снимается с **открытой ФС** (`partclone.btrfs -s /dev/mapper/...`), а не с сырого LUKS-раздела.
- Для неизвестной ФС — fallback на `partclone.dd` (побайтово).
- Сохраняется `sda2.luks-header.img` (`luksHeaderBackup`).
- `cleanup()` с `trap cleanup EXIT` закрывает mapper при любом выходе.
- В генерируемом `over.sh`: если целевой root — LUKS, запрашивается пароль, контейнер открывается, образ ФС восстанавливается внутрь mapper, контейнер закрывается.

## Последовательность работы

1. `check_dependencies` → 2. `setup_font` → 3. `show_time`/`screen_time` → 4. `select_disk`/`screen_select_disk` (lsblk) → 5. `select_partitions`/`detect_root_source` → 6. `confirm_selection`/`screen_summary` → 7. `create_backup_dir`/`screen_prefix` + описание → 8. `select_compression`/`screen_compression` → 9. `backup` → dump → (luks header) → clone → `create_restore_script`

## Git

- Коммиты на русском языке.
- Чеклист перед коммитом: `bash -n *.sh` → `shellcheck -x -i SC1090 *.sh` → коммит.
