# Linux — systemd и journalctl

## Просмотр состояния системы

| Команда | Назначение |
|---|---|
| `systemctl status` | Общее состояние системы |
| `systemctl list-units --type=service` | Загруженные активные службы |
| `systemctl list-units --type=service --all` | Все загруженные службы |
| `systemctl list-unit-files --type=service` | Установленные службы |
| `systemctl --failed` | Юниты, завершившиеся с ошибкой |
| `systemctl list-timers --all` | Таймеры |
| `systemctl list-sockets` | Активные socket-юниты |
| `systemctl get-default` | Целевой режим загрузки |
| `systemd-analyze` | Время загрузки системы |
| `systemd-analyze blame` | Время активации юнитов |
| `systemd-analyze critical-chain` | Критическая цепочка загрузки |

## Исследование службы

| Команда | Назначение |
|---|---|
| `systemctl status SERVICE` | Состояние службы |
| `systemctl cat SERVICE` | Содержимое юнита и дополнений |
| `systemctl show SERVICE` | Все свойства службы |
| `systemctl show SERVICE -p MainPID` | PID основного процесса |
| `systemctl show SERVICE -p ExecStart` | Команда запуска |
| `systemctl show SERVICE -p User` | Пользователь службы |
| `systemctl is-active SERVICE` | Проверка активности |
| `systemctl is-enabled SERVICE` | Проверка автозапуска |
| `systemctl is-failed SERVICE` | Проверка состояния failed |
| `systemctl list-dependencies SERVICE` | Зависимости службы |
| `systemctl list-dependencies --reverse SERVICE` | Обратные зависимости |

## Управление службами

Команды изменяют состояние служб. Перед выполнением необходимо
оценить влияние на приложения и пользователей.

| Команда | Назначение |
|---|---|
| `sudo systemctl start SERVICE` | Запустить |
| `sudo systemctl stop SERVICE` | Остановить |
| `sudo systemctl restart SERVICE` | Перезапустить |
| `sudo systemctl reload SERVICE` | Перечитать конфигурацию приложения |
| `sudo systemctl enable SERVICE` | Настроить автозапуск |
| `sudo systemctl disable SERVICE` | Отключить автозапуск |
| `sudo systemctl enable --now SERVICE` | Включить автозапуск и запустить |
| `sudo systemctl disable --now SERVICE` | Отключить автозапуск и остановить |
| `sudo systemctl mask SERVICE` | Запретить активацию службы |
| `sudo systemctl unmask SERVICE` | Снять запрет активации |
| `sudo systemctl daemon-reload` | Перечитать конфигурацию юнитов |
| `sudo systemctl reset-failed SERVICE` | Сбросить состояние failed |
| `sudo systemctl edit SERVICE` | Создать дополнение к юниту |

Reload поддерживается не всеми службами.
Restart может привести к временному прерыванию обслуживания.

## Расположение unit-файлов

| Каталог | Назначение |
|---|---|
| `/usr/lib/systemd/system/` | Юниты установленных пакетов |
| `/lib/systemd/system/` | Путь к юнитам в Debian/Ubuntu |
| `/etc/systemd/system/` | Локальные настройки администратора |
| `/run/systemd/system/` | Временные юниты |
| `~/.config/systemd/user/` | Пользовательские юниты |

Локальные настройки в /etc имеют приоритет над настройками пакетов.
Не рекомендуется редактировать юниты непосредственно в /usr/lib.

## Типы юнитов

| Тип | Назначение |
|---|---|
| service | Управление службами |
| socket | Активация через сокеты |
| timer | Запуск по расписанию |
| target | Группировка юнитов |
| mount | Монтирование файловых систем |
| automount | Монтирование по обращению |
| path | Активация при изменении файлов |
| slice | Группировка ресурсов через cgroups |
| scope | Управление внешними процессами |

## Пример собственной службы

Файл: /etc/systemd/system/training-web.service

    [Unit]
    Description=Training HTTP Server
    After=network.target

    [Service]
    Type=simple
    User=training
    Group=training
    WorkingDirectory=/opt/training-web
    ExecStart=/usr/bin/python3 -m http.server 8080
    Restart=on-failure
    RestartSec=5s

    [Install]
    WantedBy=multi-user.target

Пользователь training и рабочий каталог должны существовать.
Пример предназначен только для учебного окружения.

Проверка и запуск:

    sudo systemd-analyze verify /etc/systemd/system/training-web.service
    sudo systemctl daemon-reload
    sudo systemctl enable --now training-web.service
    systemctl status training-web.service
    curl http://127.0.0.1:8080/

## Основные параметры Unit

| Параметр | Назначение |
|---|---|
| Description | Описание юнита |
| After | Порядок запуска после другого юнита |
| Before | Порядок запуска перед другим юнитом |
| Wants | Мягкая зависимость |
| Requires | Обязательная зависимость |
| Conflicts | Несовместимые юниты |

After и Before определяют порядок, но сами по себе
не инициируют запуск зависимого юнита.

## Основные параметры Service

| Параметр | Назначение |
|---|---|
| Type | Модель запуска службы |
| User | Пользователь процесса |
| Group | Группа процесса |
| WorkingDirectory | Рабочий каталог |
| ExecStart | Команда запуска |
| ExecStartPre | Команда перед запуском |
| ExecStartPost | Команда после запуска |
| ExecStop | Команда остановки |
| ExecReload | Команда перечитывания конфигурации |
| Environment | Переменные окружения |
| EnvironmentFile | Файл переменных окружения |
| Restart | Политика перезапуска |
| RestartSec | Задержка перед перезапуском |
| TimeoutStartSec | Таймаут запуска |
| TimeoutStopSec | Таймаут остановки |
| StandardOutput | Направление стандартного вывода |
| StandardError | Направление вывода ошибок |

## Типы служб

| Тип | Назначение |
|---|---|
| simple | Основной процесс запускается напрямую |
| exec | Запуск считается успешным после execve |
| forking | Приложение самостоятельно уходит в фон |
| oneshot | Выполнение конечной операции |
| notify | Приложение сообщает о готовности |
| dbus | Готовность определяется регистрацией в D-Bus |

## Политики перезапуска

| Значение Restart | Назначение |
|---|---|
| no | Не перезапускать автоматически |
| always | Перезапускать после завершения |
| on-failure | Перезапускать при ошибке |
| on-success | Перезапускать при успешном завершении |
| on-abnormal | Перезапускать при аварийном завершении |
| on-watchdog | Перезапускать при срабатывании watchdog |

Явная остановка через systemctl stop не вызывает
автоматический перезапуск службы.

## Ограничение ресурсов

| Параметр | Назначение |
|---|---|
| CPUQuota=50% | Ограничение CPU половиной одного логического CPU |
| CPUWeight=100 | Относительный вес CPU |
| MemoryHigh=512M | Порог давления на память |
| MemoryMax=1G | Жёсткое ограничение памяти |
| TasksMax=100 | Ограничение количества задач |
| IOWeight=100 | Относительный вес дискового I/O |
| LimitNOFILE=65536 | Ограничение файловых дескрипторов |

## Исследование cgroups

| Команда | Назначение |
|---|---|
| `systemd-cgls` | Дерево контрольных групп |
| `systemd-cgtop` | Использование ресурсов группами |
| `systemctl show SERVICE -p ControlGroup` | Контрольная группа службы |
| `systemctl show SERVICE -p MemoryCurrent` | Текущее использование памяти |
| `systemctl show SERVICE -p TasksCurrent` | Количество задач службы |
| `cat /proc/PID/cgroup` | Принадлежность процесса к cgroups |

## Просмотр журналов

| Команда | Назначение |
|---|---|
| `journalctl` | Все доступные записи |
| `journalctl -e` | Перейти к последним записям |
| `journalctl -n 100` | Последние 100 записей |
| `journalctl -f` | Просмотр новых записей |
| `journalctl -u SERVICE` | Журнал службы |
| `journalctl -u SERVICE -f` | Журнал службы в реальном времени |
| `journalctl -u SERVICE -n 100` | Последние 100 записей службы |
| `journalctl -b` | Текущая загрузка ОС |
| `journalctl -b -1` | Предыдущая загрузка ОС |
| `journalctl --list-boots` | Доступные загрузки ОС |
| `journalctl -k` | Сообщения ядра текущей загрузки |
| `journalctl _PID=1234` | Записи конкретного PID |
| `journalctl --no-pager` | Вывод без интерактивного просмотра |
| `journalctl -o json-pretty` | Вывод в формате JSON |

## Фильтрация журналов по времени

| Команда | Назначение |
|---|---|
| `journalctl --since "30 min ago"` | Последние 30 минут |
| `journalctl --since today` | Записи за сегодня |
| `journalctl --since yesterday` | Записи со вчерашнего дня |
| `journalctl --since "10:00" --until "11:00"` | Интервал времени |
| `journalctl -u SERVICE --since "1 hour ago"` | Журнал службы за час |

## Уровни важности сообщений

| Уровень | Название |
|---|---|
| 0 | emerg |
| 1 | alert |
| 2 | crit |
| 3 | err |
| 4 | warning |
| 5 | notice |
| 6 | info |
| 7 | debug |

Примеры:

    journalctl -p err
    journalctl -p warning -b
    journalctl -u SERVICE -p err

Фильтр -p err включает уровень err и более критичные сообщения.

## Хранение журналов

| Путь | Назначение |
|---|---|
| `/var/log/journal/` | Постоянное хранение |
| `/run/log/journal/` | Временное хранение |
| `/etc/systemd/journald.conf` | Основная конфигурация |
| `/etc/systemd/journald.conf.d/` | Дополнительные настройки |

Просмотр объёма журналов:

    journalctl --disk-usage

Просмотр действующей конфигурации:

    systemd-analyze cat-config systemd/journald.conf

## Параметры journald

| Параметр | Назначение |
|---|---|
| Storage=persistent | Постоянное хранение |
| Storage=volatile | Временное хранение |
| Storage=auto | Автоматический выбор хранения |
| SystemMaxUse=1G | Ограничение постоянных журналов |
| RuntimeMaxUse=200M | Ограничение временных журналов |
| MaxRetentionSec=7day | Максимальный срок хранения |

## Очистка журналов

ВНИМАНИЕ: команды удаляют архивные журналы.
Перед выполнением убедиться, что данные не нужны
для расследования инцидентов и аудита.

    sudo journalctl --vacuum-time=7d
    sudo journalctl --vacuum-size=500M

## Сообщения ядра

| Команда | Назначение |
|---|---|
| `sudo dmesg` | Сообщения ядра |
| `sudo dmesg -T` | Сообщения с читаемым временем |
| `sudo dmesg -w` | Просмотр новых сообщений |
| `sudo dmesg --level=err,warn` | Ошибки и предупреждения |
| `journalctl -k -b` | Сообщения ядра текущей загрузки |
| `journalctl -k -b -1` | Сообщения ядра предыдущей загрузки |

## Диагностика службы

1. `systemctl status SERVICE` — определить состояние.
2. `journalctl -u SERVICE -n 100` — изучить журнал.
3. `systemctl cat SERVICE` — проверить конфигурацию.
4. `systemctl show SERVICE -p User -p ExecStart` — проверить запуск.
5. Проверить существование файлов и рабочих каталогов.
6. Проверить права пользователя службы.
7. `ss -lntup` — проверить прослушиваемые порты.
8. Проверить зависимости и доступность внешних ресурсов.
9. Устранить установленную причину неисправности.
10. Проверить состояние службы и доступность приложения.

## Типичные ошибки запуска

| Ошибка | Возможная причина |
|---|---|
| 203/EXEC | Невозможно выполнить исполняемый файл |
| 200/CHDIR | Невозможно перейти в рабочий каталог |
| 217/USER | Ошибка определения или смены пользователя |
| 216/GROUP | Ошибка определения или смены группы |
| Address already in use | Порт или адрес уже используется |
| Permission denied | Недостаточно прав доступа |
| Start request repeated too quickly | Превышен лимит попыток запуска |

## Что важно помнить

- start запускает службу, enable настраивает автозапуск.
- daemon-reload перечитывает юниты, но не перезапускает приложения.
- reload перечитывает конфигурацию самого приложения.
- active не гарантирует доступность приложения.
- After не является обязательной зависимостью.
- systemd использует cgroups для управления группами процессов.
- Службы могут активироваться через сокеты, таймеры и зависимости.
- Предыдущие загрузки доступны только при сохранении журналов.
- Причину неисправности необходимо установить до перезапуска.

## Документация

    man systemctl
    man systemd
    man systemd.unit
    man systemd.service
    man systemd.exec
    man systemd.resource-control
    man systemd.timer
    man systemd.socket
    man journalctl
    man journald.conf
    man systemd-analyze
