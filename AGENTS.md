# Руководство для агентов — mybacup

## О проекте

Bash-скрипты для резервного копирования дисков Linux/Windows и восстановления. Запускаются **только с LiveUSB Arch Linux**. Используют `partclone`, `sfdisk`, `gzip`.

| Файл | Назначение |
|------|-----------|
| `arch_bacup.sh` | Arch (vfat+btrfs), whiptail, root без шифрования |
| `omarchy_bacup.sh` | Omarchy (vfat+btrfs, root может быть в LUKS), whiptail |
| `liveBacup.sh` | Linux, CLI-меню, интерактивный выбор диска и разделов |
| `bacup_win.sh` | Windows (vfat+ntfs×2), CLI-меню, разделы №1/№3/№4 |
| `easyBacup.sh` | Linux, упрощённая: №1 boot, №2 root (автоматически) |
| `easyBacWin.sh` | Windows, упрощённая: №1 boot, №2 system (автоматически) |
| `over.sh` | Шаблон скрипта восстановления (генерируется в каждый бэкап) |
| `omarchy_bacup_help.txt` | Пошаговая пользовательская инструкция: бэкап Omarchy на внешний носитель (скриптами не используется, на неё ссылается README) |
| `sda.dump` | Артефакт — пример вывода sfdisk, скриптами не используется |
| `SESSION_NOTES.md` | Исторические заметки, могут быть устаревшими |

---

## Критические правила

- **Общение на русском языке** — комментарии, сообщения, коммиты
- **Раскладка клавиатуры EN (US)** — скрипты ставят `setfont ter-v32b` (fallback `cybercafe-narrow`) для отображения кириллицы
- **Требуется root** — все скрипты проверяют `$EUID -ne 0`
- **Целевой диск НЕ должен быть смонтирован**
- **На хост-системе скрипты не запускать** — предназначены для LiveUSB Arch Linux, работают с реальными дисками (разрушительно). Проверка — только `bash -n`/shellcheck или тестирование в ВМ.

## Ключевой подводный камень: over.sh вшит в каждый скрипт

Скрипт восстановления `over.sh` **не генерируется из файла `over.sh` в корне репозитория** — он вшит heredoc'ом (`<<'OVER_EOF'`) в функцию `create_restore_script()` **каждого** скрипта бэкапа. Изменения логики восстановления нужно вносить в heredoc внутри всех шести скриптов (и в шаблон `over.sh` в корне, чтобы он не рассинхронизировался).

---

## Команды проверки

```bash
# Синтаксис всех скриптов
for s in *.sh; do bash -n "$s" && echo "OK: $s" || echo "ERROR: $s"; done

# ShellCheck
shellcheck -x -i SC1090 *.sh
```

Зависимости проверяются только на LiveUSB (`command -v` по каждой утилите — см. `check_dependencies()`).

---

## Стиль кодирования

| Правило | Значение |
|---------|----------|
| Интерпретатор | `#!/bin/bash` |
| Strict mode | `set -euo pipefail` (CLI-скрипты); `set -o pipefail` (whiptail-скрипты) |
| Отступы | 4 пробела |
| Макс. длина строки | 80 символов (по возможности) |
| Именование | переменные snake_case, константы UPPER_CASE |
| Комментарии | на русском |
| Кавычки | всегда, особенно вокруг переменных; `local` для локальных переменных |

### Структура файла
```
shebang → заголовок-описание → root check → глобальные переменные →
check_dependencies() → функции → main() → main "$@"
```

---

## Зависимости

| Утилита | Пакет | Нужна для |
|---------|-------|-----------|
| `partclone.vfat` / `partclone.btrfs` / `partclone.ntfs` | partclone | все скрипты (по типу ФС) |
| `sfdisk`, `lsblk`, `blkid` | util-linux | все скрипты |
| `gzip` / `zcat` | gzip | все скрипты |
| `whiptail` | libnewt | только `arch_bacup.sh`, `omarchy_bacup.sh` |
| `cryptsetup` | cryptsetup | только `omarchy_bacup.sh` |
| `setfont` | kbd/terminus-font | все скрипты |

---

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

Степени сжатия gzip: `--fast`, `-6`, `--best` (выбор через `select_compression`/`screen_compression`).

### NVMe/mmcblk-префикс

Для NVMe/mmcblk разделы имеют префикс `p` (`nvme0n1p1`). Скрипты различают диски через `[[ "$namedisk" =~ ^nvme ]]`. При восстановлении `over.sh` переписывает строку `device:` в `sda.dump`, если целевой диск называется иначе (смена NVMe ↔ SATA) — см. `old_is_nvme` в heredoc.

---

## Ключевые команды бэкапа/восстановления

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
cryptsetup close omarchy_backup_root

# Восстановление
zcat ./sda1.pcl.gz | partclone.vfat  -r -N -o /dev/$boot
zcat ./sda2.pcl.gz | partclone.btrfs -r -N -o /dev/$root_target
```

---

## Особенности omarchy_bacup.sh

- Поддерживает root на `btrfs` внутри `LUKS2` (типичный layout Omarchy).
- `detect_root_source()`: если `FSTYPE=crypto_LUKS` — предлагает уже открытый `/dev/mapper/*` (если есть), иначе `unlock_luks_partition()` запрашивает пароль и открывает контейнер.
- Образ root снимается с **открытой ФС** (`partclone.btrfs -s /dev/mapper/...`), а не с сырого LUKS-раздела.
- Сохраняется `sda2.luks-header.img` для аварийного восстановления заголовка.
- В генерируемом `over.sh`: если целевой root — LUKS, запрашивается пароль, контейнер открывается, образ ФС восстанавливается внутрь mapper, контейнер закрывается.

---

## Последовательность работы скриптов

1. `check_dependencies` — проверка утилит
2. `setup_font` — шрифт ter-v32b для кириллицы
3. `show_time`/`screen_time` — отображение/установка системного времени
4. `select_disk`/`screen_select_disk` — выбор диска (lsblk)
5. `select_partitions`/`detect_root_source` — выбор разделов или определение источника root (LUKS)
6. `confirm_selection`/`screen_summary` — подтверждение
7. `create_backup_dir`/`screen_prefix` + описание — директория и метаданные
8. `select_compression`/`screen_compression` — выбор сжатия
9. `backup` → dump → (luks header) → clone → `create_restore_script`

---

## Git

- Коммиты на русском языке
- Чеклист перед коммитом: `bash -n *.sh` → `shellcheck -x -i SC1090 *.sh` → коммит
