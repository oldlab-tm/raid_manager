![Version](https://img.shields.io/badge/Version-v1.0-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Linux%20x86__64-blue)
![StorCLI](https://img.shields.io/badge/StorCLI-StorCLI%20%7C%20StorCLI2-orange)
![License](https://img.shields.io/badge/License-Proprietary-lightgrey)

# OLDLAB RAID Manager v1.0

Автономное интерактивное консольное приложение для диагностики, сбора логов, экспорта HTML-отчётов, настройки и прошивки аппаратных RAID/HBA-контроллеров LSI / Avago / Broadcom (на базе **StorCLI** и **StorCLI2**) для Linux (Ubuntu / Debian / Kali).

## Основные возможности
* **Диагностика и отчёты:** сбор 5 базовых логов, экспресс-проверка массивов, SMART и BBU/CacheVault, сводная таблица дисков на одном экране, низкоуровневый лог прошивки (`termlog`), экспорт HTML-отчёта.
* **Оффлайн-передача данных:** встроенный HTTP-сервер с автоназначением IP (`192.168.77.1`) и временным открытием порта в файрволе для скачивания логов по прямому кабелю RJ-45, а также автосброс ZIP-архива на USB-флешку.
* **Обслуживание:** подсветка слота в корзине (`Locate / Blink`), проверка и очистка `Foreign Config`, интерактивная консоль StorCLI с историей команд, проверкой синтаксиса и автодополнением по `Tab` с подсказками на русском языке, встроенный справочник команд и `MANUAL.txt`.
* **Администрирование (защищено паролем):** обновление прошивки контроллера (`FW` / `noverchk` / `BIOS` / `resetnow`) с проверкой версий и автобэкапом, переключение режимов (`RAID` / `HBA` / `JBOD`), ручной бэкап и восстановление конфигурации (`.cfg`), создание/удаление RAID-массивов.

## Скриншоты интерфейса

### Главное меню и управление контроллером
![Главное меню OLDLAB RAID Manager](screenshot1.png)

### Диагностика и сводка параметров
![Диагностика OLDLAB RAID Manager](screenshot2.png)

## Установка
1. Клонируйте репозиторий или скачайте файлы релиза:
   ```bash
   git clone https://github.com
   cd raid_manager
   ```
2. Скопируйте скомпилированный бинарник и мануал в систему (проприетарные утилиты `storcli64` / `storcli2` от Broadcom поместите в `/usr/bin/` самостоятельно):
   ```bash
   sudo cp oldlab-raid /usr/bin/oldlab-raid
   sudo chmod 700 /usr/bin/oldlab-raid
   sudo mkdir -p /usr/share/doc/oldlab-raid /usr/share/oldlab-raid/firmware
   sudo cp MANUAL.txt /usr/share/doc/oldlab-raid/MANUAL.txt
   ```
3. Запустите консольное приложение из любой папки:
   ```bash
   sudo oldlab-raid
   ```

---
© 2026 OLDLAB. Все права защищены. | Контакты: oldlab.tm@gmail.com

## Важно: загрузка StorCLI и файлов прошивок
По лицензионным причинам проприетарные утилиты Broadcom и образы микропрограмм не входят в состав репозитория:
1. Скачайте утилиты `storcli64` (ветки `007.xxxx`) и/или `storcli2` с официального портала поддержки Broadcom (https://broadcom.com) и скопируйте их в `/usr/bin/`.
2. Скачайте нужные образы прошивок контроллеров (`.rom` / `.bin`) отдельно и поместите их в каталог `/usr/share/oldlab-raid/firmware/` или в рабочую папку запуска.

## Создание ярлыка для запуска с Рабочего стола (при ручной установке)
Чтобы запускать программу двойным кликом с автоматическим сохранением логов и `MANUAL.txt` в папку `OLDLAB_RAID` на Рабочем столе:

1. Создайте скрипт-обёртку `/usr/bin/oldlab-raid-gui`:
   ```bash
   sudo tee /usr/bin/oldlab-raid-gui > /dev/null << 'WRAP'
   #!/usr/bin/env bash
   WORK_DIR="\$HOME/Рабочий стол/OLDLAB_RAID"
   [ ! -d "\(HOME/Рабочий стол" ] && WORK_DIR="\)HOME/Desktop/OLDLAB_RAID"
   mkdir -p "\$WORK_DIR"
   cd "\$WORK_DIR" || exit 1
   echo "=== OLDLAB RAID Manager ==="
   echo "Рабочая папка: \$WORK_DIR"
   sudo /usr/bin/oldlab-raid
   echo ""
   read -rp "Нажмите Enter, чтобы закрыть окно..."
   WRAP
   sudo chmod 755 /usr/bin/oldlab-raid-gui
   ```

2. Создайте ярлык в меню приложений и скопируйте его на Рабочий стол:
   ```bash
   sudo tee /usr/share/applications/oldlab-raid.desktop > /dev/null << 'DESK'
   [Desktop Entry]
   Version=1.0
   Type=Application
   Name=OLDLAB RAID Manager
   Comment=Диагностика и прошивка RAID-контроллеров (StorCLI / StorCLI2)
   Exec=/usr/bin/oldlab-raid-gui
   Icon=drive-harddisk
   Terminal=true
   Categories=System;Utility;
   DESK

   DESK_DIR="\$HOME/Рабочий стол"
   [ ! -d "\(DESK_DIR" ] && DESK_DIR="\)HOME/Desktop"
   cp /usr/share/applications/oldlab-raid.desktop "\$DESK_DIR/"
   chmod +x "\$DESK_DIR/oldlab-raid.desktop"
   ```
   *(При первом запуске в GNOME нажмите по ярлыку правой кнопкой мыши и выберите **«Разрешить запуск»**.)*

---
`#StorCLI` `#StorCLI2` `#MegaRAID` `#Broadcom` `#LSI` `#RAID` `#Linux` `#Ubuntu` `#Debian` `#SysAdmin` `#ServerAdministration` `#HardwareRAID` `#HBA` `#JBOD` `#SMART` `#OLDLAB`
