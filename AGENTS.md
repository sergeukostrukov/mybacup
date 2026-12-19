# Руководство для агентов — mybacup

## О проекте

Bash-скрипты для резервного копирования дисков Linux/Windows и восстановления из бэкапа. Запускаются с LiveUSB Arch Linux. Используют `partclone`, `sfdisk`, `gzip`.

```
.
├── arch_bacup.sh     # Arch Linux (vfat + btrfs), whiptail, root без шифрования
├── omarchy_bacup.sh  # Omarchy (vfat + btrfs), whiptail, root может быть в LUKS
├── liveBacup.sh      # Linux (btrfs + vfat) — полная версия, интерактивный выбор разделов
├── bacup_win.sh      # Windows (ntfs + vfat) — полная версия, 3 раздела (boot + ntfs×2)
├── easyBacup.sh      # Linux (btrfs + vfat) — упрощённая, разделы определяются автоматически (№1, №2)
├── easyBacWin.sh     # Windows (ntfs + vfat) — упрощённая, разделы автоматически (№1 boot, №2 system)
├── over.sh           # Пример/шаблон скрипта восстановления (также генерируется в каждый бекап)
├── README.md
├── AGENTS.md
└── SESSION_NOTES.md
```

**Файла `archSnap.sh` в репозитории больше нет** — не ссылаться на него.

---

## Критические правила

- **Общение на русском языке** — все комментарии, сообщения, коммиты на русском
- **Раскладка клавиатуры EN (US)** — скрипты используют `setfont ter-v32b` для отображения кириллицы, но ввод только на английском
- **Требуется root** — все скрипты проверяют `$EUID -ne 0`
- **Целевой диск НЕ должен быть смонтирован**
- **Не запускать на хост-системе** — предназначены для LiveUSB Arch Linux

---

## Команды проверки

```bash
# Синтаксис всех скриптов
for s in *.sh; do bash -n "$s" && echo "OK: $s" || echo "ERROR: $s"; done

# ShellCheck
shellcheck -x -i SC1090 *.sh

# Проверка зависимостей
for cmd in partclone.vfat partclone.btrfs partclone.ntfs sfdisk gzip lsblk cryptsetup blkid whiptail; do
    command -v "$cmd" >/dev/null 2>&1 || echo "Missing: $cmd"
done
```

---

## Стиль кодирования

| Правило | Значение |
|---------|----------|
| Интерпретатор | `#!/bin/bash` |
| Strict mode | `set -euo pipefail` (для новых/перерабатываемых скриптов; в части старых может быть `set -o pipefail`) |
| Отступы | 4 пробела |
| Макс. длина строки | 80 символов (по возможности) |
| Именование переменных | snake_case |
| Константы | UPPER_CASE + readonly (где уместно) |
| Комментарии | на русском |
| Кавычки | всегда, особенно вокруг переменных |
| `local` | для всех локальных переменных в функциях |

### Структура файла
```
shebang → заголовок-описание → root check → глобальные переменные →
check_dependencies() → функции → main() → main "$@"
```

---

## Зависимости

| Утилита | Пакет |
|---------|-------|
| `partclone.vfat` / `partclone.btrfs` / `partclone.ntfs` / `partclone.dd` | partclone |
| `sfdisk`, `lsblk`, `blkid` | util-linux |
| `gzip` / `zcat` | gzip |
| `cryptsetup` | cryptsetup |
| `whiptail` | libnewt/newt |
| `setfont` | kbd (шрифт ter-v32b) |

---

## Схема бекапа

```
[префикс]YYYY-MM-DD-HHMM-SS/
├── sda.dump              # Таблица разделов (sfdisk -d)
├── sda1.pcl.gz           # boot (vfat)
├── sda2.pcl.gz           # root/system (btrfs/ntfs/др.)
├── sda2.luks-header.img  # Заголовок LUKS (только omarchy_bacup.sh, если root в LUKS)
├── sda3.pcl.gz           # ntfs данные (только bacup_win.sh)
├── sda4.pcl.gz           # ntfs данные (только bacup_win.sh)
├── readme.txt            # Описание, время, сжатие, метаданные
└── over.sh               # Скрипт восстановления (генерируется)
```

### Различия по скриптам

| Скрипт | Разделы | ФС | Выбор разделов | Особенности |
|--------|---------|----|----------------|-------------|
| arch_bacup.sh | №1, №2 | vfat + btrfs | Авто (по диску) | whiptail, root без LUKS |
| omarchy_bacup.sh | №1, №2 | vfat + btrfs (внутри LUKS или без) | Авто (по диску) | whiptail, открытие LUKS, бэкап ФС из mapper, бэкап LUKS header |
| liveBacup.sh | №1, №2 | vfat + btrfs | Интерактивный | CLI-меню |
| bacup_win.sh | №1, №3, №4 | vfat + ntfs×2 | Интерактивный | Windows-разметка |
| easyBacup.sh | №1, №2 | vfat + btrfs | Авто | Упрощённый |
| easyBacWin.sh | №1, №2 | vfat + ntfs | Авто | Упрощённый |

### NVMe/mmcblk-префикс
Для NVMe/mmcblk дисков разделы имеют префикс `p`: `nvme0n1p1`, `mmcblk0p1`. Скрипты должны обрабатывать это через проверку имени диска.

---

## Ключевые команды бэкапа/восстановления

```bash
# Сохранение таблицы разделов
sfdisk -d "/dev/$namedisk" > "./$bacdir/sda.dump"

# Клонирование (backup)
partclone.vfat  -c -N -s "/dev/$boot_part" | gzip -c $compression > "./$bacdir/sda1.pcl.gz"
partclone.btrfs -c -N -s "/dev/$root_part" | gzip -c $compression > "./$bacdir/sda2.pcl.gz"
partclone.ntfs  -c -N -s "/dev/$ntfs_part" | gzip -c $compression > "./$bacdir/sda3.pcl.gz"

# LUKS (omarchy_bacup.sh)
cryptsetup open "/dev/$root" omarchy_backup_root --type luks -
cryptsetup luksHeaderBackup "/dev/$root" --header-backup-file "./$bacdir/sda2.luks-header.img"
cryptsetup close omarchy_backup_root

# Восстановление
zcat ./sda1.pcl.gz | partclone.vfat  -r -N -o /dev/$boot
zcat ./sda2.pcl.gz | partclone.btrfs -r -N -o /dev/$root_target
```

---

## Особенности omarchy_bacup.sh

- Поддерживает root на `btrfs` внутри `LUKS2` (типичный layout Omarchy).
- Если раздел root имеет `FSTYPE=crypto_LUKS`, скрипт:
  - предлагает использовать уже открытый `/dev/mapper/*` (если есть);
  - иначе запрашивает пароль и открывает контейнер.
- Образ root снимается с **открытой файловой системы** (`partclone.btrfs -s /dev/mapper/...`), а не с сырого LUKS-раздела.
- Сохраняется `sda2.luks-header.img` для аварийного восстановления заголовка.
- В `over.sh` при восстановлении: если целевой root — LUKS, запрашивается пароль, контейнер открывается, образ ФС восстанавливается внутрь mapper, затем контейнер закрывается.

---

## Последовательность работы скриптов

1. `check_dependencies` — проверка утилит
2. `setup_font` — шрифт ter-v32b для кириллицы
3. `show_time`/`screen_time` — отображение/установка системного времени
4. `select_disk`/`screen_select_disk` — выбор диска (lsblk)
5. `select_partitions`/`detect_root_source` — выбор разделов или определение источника root (для LUKS)
6. `confirm_selection`/`screen_summary` — подтверждение
7. `create_backup_dir`/`screen_prefix` + описание — создание директории и метаданных
8. `select_compression`/`screen_compression` — выбор сжатия
9. `backup` → dump → (luks header) → clone → create_restore_script

---

## Git

- Коммиты на русском языке
- `git commit -m "Краткое описание изменений"`
- Чеклист: `bash -n *.sh` → `shellcheck -x -i SC1090 *.sh` → коммит

## Отладка

```bash
bash -x script.sh 2>&1 | tee debug.log
time bash script.sh
```
