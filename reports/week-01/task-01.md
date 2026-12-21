1. Исследование процессов
 - Определить количество запущенных процессов и потоков:

top показывает 112 tasks (процессы?), htop показывает 30 tasks и 23 thr (подозреваю что это потоки) и 82 kthr (хз что это такое)
читал man top про Linux Memory Types - мало что понял. 4 типа памяти: приватная, общая, анонимная и подкреплённый файлом - в это надо закапываться?

 - Найти пять процессов, потребляющих больше всего CPU.

смотрел top/htop, сортировка по CPU особо ничего не дает, система без нагрузки, в простое.
или нужно было какой-то командой отфильтровать эти данные?

 - Найти пять процессов, потребляющих больше всего оперативной памяти.

по памяти практически такая же история, только чуть более наглядная в htop, но в top почти все по нулям.
нагрузка видимо считается совсем по разному, как и частота обновления данных разная.

запросил команду у DeepSeek, все оказалось гораздо проще:
ps aux --sort=-%mem | head -n 6
ps aux --sort=-%сpu | head -n 6

 - Выбрать произвольный процесс и определить его родительский процесс, пользователя, количество потоков и время запуска.

ps -p 1106 -o pid,ppid,user,nlwp,lstart,cmd

ps axjf - набор флагов показывает в древовидном виде структуру подпроцессов

ps -eLf - набор флагов показывает список процессов с информациях о их потоках

PID	ID процесса (все потоки одного процесса имеют одинаковый PID)
LWP	ID легковесного процесса (Light Weight Process), то есть ID потока
NLWP	количество потоков в данном процессе (Number of Light Weight Processes)
PPID	ID родительского процесса

Если процесс имеет несколько потоков, вы увидите несколько строк с одинаковым PID, но разными LWP. 
NLWP показывает общее количество потоков в этом процессе.

 - Исследовать содержимое каталога /proc/<PID>/.

содержимое директории процесса содержит набор файлов и директорий с различной системной информацией

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ cat children
1123 

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ cat clear_refs
cat: clear_refs: Permission denied

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ sudo cat clear_refs
cat: clear_refs: Invalid argument

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ cat cmdline
sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ cd comm
-bash: cd: comm: Not a directory

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ cat comm
sshd

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ cat environ
cat: environ: Permission denied

ubuntu@ubuntuserverm1:/proc/1106/task/1106$ sudo cat environ
hd -D [listener] 0 of 10-100 startups=



2. Работа с top
Разобраться в значении следующих показателей:
 - Load Average.

system load avg over the last 1, 5 and 15 minutes

 : - Tasks.

Line 1 shows total tasks or threads, depending on the state of the Threads-mode toggle.  That total is further classified as:
           running; sleeping; stopped; zombie

top -H или в работающем интерфейсе нажать H (переключается между Tasks и Threads)

 - CPU: us, sy, ni, id, wa, hi, si, st.

us : время выполнения пользовательских процессов без nice-приоритета 
sy : время выполнения процессов ядра
ni : время выполнения пользовательских процессов с nice-приоритетом
id : время, проведённое в обработчике простоя ядра
wa : время ожидания завершения ввода-вывода
hi : время, затраченное на обслуживание аппаратных прерываний
si : время, затраченное на обслуживание программных прерываний
st : время, отнятое у этой виртуальной машины гипервизором

что такое nice-приоритет?

 - Total, free, used, buff/cache.

MiB Mem :   2627.8 total,   1933.8 free,    329.6 used,    450.7 buff/cache
free + used + buff/cache = 2714.1

вопрос: куда потерялось целых 86,3 миб?
похоже это не отображаемый кусок SReclaimable памяти, хз что за память

cat /proc/meminfo | grep -E "MemTotal|MemFree|MemAvailable|Buffers|Cached|SReclaimable|Slab"
awk '/^(MemTotal|MemFree|MemAvailable|Buffers|Cached|SReclaimable|Slab):/ {printf "%-16s %8.1f MiB\n", $1, $2/1024}' /proc/meminfo

       Line 1 reflects physical memory, classified as:
           total          ( MemTotal )
           free           ( MemFree )
           used           ( MemTotal - MemAvailable )
           buff/cache     ( Buffers + Cached + SReclaimable )

       Line 2 reflects mostly virtual memory, classified as:
           total          ( SwapTotal )
           free           ( SwapFree )
           used           ( SwapTotal - SwapFree )
           avail          ( MemAvailable, which is physical memory )

 - PID, PR, NI, VIRT, RES, SHR, S, %CPU, %MEM, TIME+.
Научиться сортировать процессы по потреблению CPU и памяти, отображать потоки и фильтровать процессы по пользователю.

PID -- Идентификатор процесса (Process Id)
Уникальный идентификатор процесса задачи, который периодически переполняется (wraps), но никогда не начинается заново с нуля. В терминах ядра это планируемая (dispatchable) сущность, определяемая структурой task_struct.

Это значение также может использоваться как: идентификатор группы процессов (см. PGRP); идентификатор сессии для лидера сессии (см. SID); идентификатор группы потоков для лидера группы потоков (см. TGID); и идентификатор группы процессов терминала для лидера группы процессов (см. TPGID).

PPID -- Идентификатор родительского процесса (Parent Process Id)
Идентификатор процесса (pid) родителя задачи.

PR -- Приоритет (Priority)
Приоритет планирования задачи. Если в этом поле вы видите rt, это означает, что задача выполняется с приоритетом планирования реального времени (real time).

В Linux приоритет реального времени несколько вводит в заблуждение, поскольку традиционно сама операционная система не была вытесняемой (preemptible). И хотя ядро 2.6 можно сделать в основном вытесняемым, это не всегда так.

NI -- Значение nice (Nice Value)
Значение nice задачи. Отрицательное значение nice означает более высокий приоритет, положительное - более низкий. Ноль в этом поле означает, что приоритет не будет корректироваться при определении планируемости задачи.

Примечание: это значение влияет на приоритет планирования только относительно других процессов в той же autogroup. См. поля AGID и AGNI для дополнительной информации об autogroup.

VIRT -- Размер виртуальной памяти (KiB)
Общий объём виртуальной памяти, используемой задачей. Он включает весь код, данные и разделяемые библиотеки, а также страницы, выгруженные в swap, и страницы, которые были отображены, но не использованы.

См. OVERVIEW, Linux Memory Types для дополнительных деталей.

RES -- Размер резидентной памяти (KiB)
Подмножество виртуального адресного пространства (VIRT), представляющее невыгруженную физическую память, которую задача использует в данный момент. Это также сумма полей RSan, RSfd и RSsh.

Он может включать приватные анонимные страницы, приватные страницы, отображённые на файлы (включая образы программ и разделяемые библиотеки), а также разделяемые анонимные страницы. Вся такая память подкреплена файлом подкачки, представленным отдельно в SWAP.

Наконец, это поле может также включать разделяемые страницы, подкреплённые файлами, которые при модификации действуют как выделенный файл подкачки и, таким образом, никогда не влияют на SWAP.

См. OVERVIEW, Linux Memory Types для дополнительных деталей.

SHR -- Размер разделяемой памяти (KiB)
Подмножество резидентной памяти (RES), которое может использоваться другими процессами. Оно включает разделяемые анонимные страницы и разделяемые страницы, подкреплённые файлами. Оно также включает приватные страницы, отображённые на файлы, представляющие образы программ и разделяемые библиотеки.

См. OVERVIEW, Linux Memory Types для дополнительных деталей.

S -- Состояние процесса (Process Status)
Состояние задачи, которое может быть одним из:

D = непрерываемый сон (uninterruptible sleep)

I = простой (idle)

R = выполняется (running)

S = спит (sleeping)

T = остановлен сигналом управления заданиями (stopped by job control signal)

t = остановлен отладчиком во время трассировки (stopped by debugger during trace)

Z = зомби (zombie)

Задачи, отображаемые как выполняющиеся, правильнее считать готовыми к выполнению - их task_struct просто представлена в очереди выполнения Linux. Даже без настоящей SMP-машины вы можете увидеть множество задач в этом состоянии в зависимости от интервала задержки top и значения nice.

%CPU -- Использование CPU (CPU Usage)
Доля задачи в прошедшем времени CPU с момента последнего обновления экрана, выраженная в процентах от общего времени CPU.

В настоящей SMP-среде, если процесс многопоточный и top не работает в режиме Threads, могут сообщаться значения больше 100%. Вы переключаете режим Threads интерактивной командой H.

Также для многопроцессорных сред, если режим Irix выключен, top будет работать в режиме Solaris, где использование CPU задачей делится на общее количество CPU. Вы переключаете режимы Irix/Solaris интерактивной командой I.

Примечание: при работе в режиме просмотра леса (V) со свёрнутыми дочерними процессами (v) это поле также будет включать время CPU этих невидимых дочерних процессов. См. раздел 4c. TASK AREA Commands, CONTENT для дополнительной информации о переключателях V и v.

%MEM -- Использование памяти (RES)
Текущая резидентная доля задачи в доступной физической памяти.

См. OVERVIEW, Linux Memory Types для дополнительных деталей.

TIME -- Время CPU (CPU Time)
Общее время CPU, использованное задачей с момента её запуска. Когда режим Cumulative включён, каждый процесс перечисляется с временем CPU, которое он и его завершённые дочерние процессы использовали. Вы переключаете режим Cumulative командой S, которая является одновременно опцией командной строки и интерактивной командой. См. интерактивную команду S для дополнительной информации об этом режиме.

TIME+ -- Время CPU, сотые доли (CPU Time, hundredths)
То же, что TIME, но с большей гранулярностью через сотые доли секунды.

Как в top сортировать по CPU и памяти, отображать потоки и фильтровать по пользователю
Сортировка по CPU: по умолчанию top уже сортирует по %CPU (по убыванию). Если нужно переключиться обратно на сортировку по CPU, нажмите P (верхний регистр).

Сортировка по памяти: нажмите M (верхний регистр) - процессы отсортируются по %MEM (по убыванию).

Отображение потоков: нажмите H (верхний регистр) - переключение режима Threads. Также можно запустить сразу с опцией top -H.

Фильтрация по пользователю: нажмите u (нижний регистр), затем введите имя пользователя (например, www-data) и нажмите Enter. Альтернативно можно запустить сразу: top -u www-data.

Дополнительно: чтобы скрыть простаивающие процессы, нажмите i (нижний регистр) или запустите top -i.




3. Управление процессами
 - Запустить фоновый процесс.

создал файл /home/ubuntu/app.py
его честно нагенерила нейронка, но мог бы и сам такой сделать, за минут 20



#!/usr/bin/env python3
"""
Простой фоновый процесс для демонстрации запуска через nohup / systemd.
Пишет метку времени в лог каждые 5 секунд.
"""

import logging
import signal
import sys
import time
from datetime import datetime

# Настройка логирования: вывод в stdout (systemd/journald подхватит автоматически)
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
    handlers=[logging.StreamHandler(sys.stdout)],
)
log = logging.getLogger("myapp")

# Флаг для корректной остановки
running = True


def handle_signal(signum, frame):
    """Обработчик SIGTERM/SIGINT — корректное завершение."""
    global running
    log.info("Получен сигнал %s, завершаю работу...", signum)
    running = False


# Регистрируем обработчики сигналов
signal.signal(signal.SIGTERM, handle_signal)
signal.signal(signal.SIGINT, handle_signal)


def main():
    log.info("Приложение запущено (PID=%d)", __import__("os").getpid())
    counter = 0

    while running:
        counter += 1
        now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log.info("Тик #%d, время: %s", counter, now)

        # Спим 5 секунд, но проверяем флаг каждую секунду,
        # чтобы быстро реагировать на сигнал остановки
        for _ in range(5):
            if not running:
                break
            time.sleep(1)

    log.info("Приложение остановлено. Всего тиков: %d", counter)
    return 0


if __name__ == "__main__":
    sys.exit(main())

далее создал файл 
/etc/systemd/system/myapp.service

[Unit]
Description=My Background App
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu
ExecStart=/usr/bin/python3 /home/ubuntu/app.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target


обновил службу демонов: sudo systemctl daemon-reload
включил авто запуск: sudo systemctl enable --now myapp.service
просмотрел логи в реал тайме: journalctl -u myapp.service -f


 - Найти его PID.

Самое просто было ввести ps x и глазами найти этот процесс, но я хотел найти процесс по имени приложения, честно читал и грепал man ps, но так ничего и не нашелсходил в нейронку, она подсказала такой вариант ps -o comm=app.py, но результат был больше одной записи моего приложения, почему так я не понял
вариант просмотра всех демонов из под моего пользователя ps -u ubuntu тоже так себе, более наглядным пожалуй будет вариант ps -u ubuntu -o pid,command, но тут тоже больше одного варианта. я так и не понял как мне вывести конкретно по имени только один мой конкретный сервис. это от меня требовалось в данном задании?

 - Приостановить выполнение процесса и проверить его состояние.

ubuntu@ubuntuserverm1:~$ sudo systemctl freeze myapp
ubuntu@ubuntuserverm1:~$ sudo systemctl status myapp
● myapp.service - My Background App
     Loaded: loaded (/etc/systemd/system/myapp.service; enabled; preset: enabled)
     Active: active (running) (frozen) since Mon 2026-12-21 15:48:23 UTC; 24s ago
 Invocation: 9b9c2f615d394f1d859bd723d55bc205
   Main PID: 2505 (python3)
      Tasks: 1 (limit: 2051)
     Memory: 9.3M (peak: 9.3M)
        CPU: 43ms
     CGroup: /system.slice/myapp.service
             └─2505 /usr/bin/python3 /home/ubuntu/app.py

Dec 21 15:48:23 ubuntuserverm1 systemd[1]: Started myapp.service - My Background App.
Dec 21 15:48:23 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:23 [INFO] Приложение запущено (PID=2505)
Dec 21 15:48:23 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:23 [INFO] Тик #1, время: 2026-12-21 15:48:23
Dec 21 15:48:28 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:28 [INFO] Тик #2, время: 2026-12-21 15:48:28
Dec 21 15:48:33 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:33 [INFO] Тик #3, время: 2026-12-21 15:48:33
Dec 21 15:48:38 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:38 [INFO] Тик #4, время: 2026-12-21 15:48:38
Dec 21 15:48:43 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:43 [INFO] Тик #5, время: 2026-12-21 15:48:43
Dec 21 15:48:45 ubuntuserverm1 systemd[1]: myapp.service: Unit now frozen.

 - Возобновить выполнение.

ubuntu@ubuntuserverm1:~$ sudo systemctl thaw myapp
ubuntu@ubuntuserverm1:~$ sudo systemctl status myapp
● myapp.service - My Background App
     Loaded: loaded (/etc/systemd/system/myapp.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-21 15:48:23 UTC; 43s ago
 Invocation: 9b9c2f615d394f1d859bd723d55bc205
   Main PID: 2505 (python3)
      Tasks: 1 (limit: 2051)
     Memory: 9.3M (peak: 9.3M)
        CPU: 43ms
     CGroup: /system.slice/myapp.service
             └─2505 /usr/bin/python3 /home/ubuntu/app.py

Dec 21 15:48:23 ubuntuserverm1 systemd[1]: Started myapp.service - My Background App.
Dec 21 15:48:23 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:23 [INFO] Приложение запущено (PID=2505)
Dec 21 15:48:23 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:23 [INFO] Тик #1, время: 2026-12-21 15:48:23
Dec 21 15:48:28 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:28 [INFO] Тик #2, время: 2026-12-21 15:48:28
Dec 21 15:48:33 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:33 [INFO] Тик #3, время: 2026-12-21 15:48:33
Dec 21 15:48:38 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:38 [INFO] Тик #4, время: 2026-12-21 15:48:38
Dec 21 15:48:43 ubuntuserverm1 python3[2505]: 2026-12-21 15:48:43 [INFO] Тик #5, время: 2026-12-21 15:48:43
Dec 21 15:48:45 ubuntuserverm1 systemd[1]: myapp.service: Unit now frozen.
Dec 21 15:49:04 ubuntuserverm1 systemd[1]: myapp.service: Unit now thawed.
Dec 21 15:49:06 ubuntuserverm1 python3[2505]: 2026-12-21 15:49:06 [INFO] Тик #6, время: 2026-12-21 15:49:06

 - Изменить его приоритет.

ubuntu@ubuntuserverm1:~$ ps -u ubuntu -o pid,pri,command
    PID PRI COMMAND
   1289  19 /usr/lib/systemd/systemd --user
   1291  19 (sd-pam)
   1406  19 sshd-session: ubuntu@pts/0
   1407  19 -bash
   1682  19 journalctl -u myapp.service -f
   1821  19 journalctl -u myapp.service -f
   2505  19 /usr/bin/python3 /home/ubuntu/app.py
   2682  19 ps -u ubuntu -o pid,pri,command
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$ renice -n 18 -p 2505
2505 (process ID) old priority 0, new priority 18
ubuntu@ubuntuserverm1:~$ ps -u ubuntu -o pid,pri,command
    PID PRI COMMAND
   1289  19 /usr/lib/systemd/systemd --user
   1291  19 (sd-pam)
   1406  19 sshd-session: ubuntu@pts/0
   1407  19 -bash
   1682  19 journalctl -u myapp.service -f
   1821  19 journalctl -u myapp.service -f
   2505   1 /usr/bin/python3 /home/ubuntu/app.py
   2703  19 ps -u ubuntu -o pid,pri,command
ubuntu@ubuntuserverm1:~$

приоритет сменил, но не понял почему выставлял 18, а поставился 1?

 - Корректно завершить процесс.

ubuntu@ubuntuserverm1:~$ sudo systemctl stop myapp
[sudo: authenticate] Password:
ubuntu@ubuntuserverm1:~$ sudo systemctl status myapp
○ myapp.service - My Background App
     Loaded: loaded (/etc/systemd/system/myapp.service; enabled; preset: enabled)
     Active: inactive (dead) since Mon 2026-12-21 16:04:54 UTC; 6s ago
   Duration: 16min 30.924s
 Invocation: 9b9c2f615d394f1d859bd723d55bc205
    Process: 2505 ExecStart=/usr/bin/python3 /home/ubuntu/app.py (code=exited, status=0/SUCCESS)
   Main PID: 2505 (code=exited, status=0/SUCCESS)
   Mem peak: 9.6M
        CPU: 365ms

Dec 21 16:04:33 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:33 [INFO] Тик #191, время: 2026-12-21 16:04:33
Dec 21 16:04:38 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:38 [INFO] Тик #192, время: 2026-12-21 16:04:38
Dec 21 16:04:43 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:43 [INFO] Тик #193, время: 2026-12-21 16:04:43
Dec 21 16:04:48 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:48 [INFO] Тик #194, время: 2026-12-21 16:04:48
Dec 21 16:04:53 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:53 [INFO] Тик #195, время: 2026-12-21 16:04:53
Dec 21 16:04:54 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:54 [INFO] Получен сигнал 15, завершаю работу...
Dec 21 16:04:54 ubuntuserverm1 systemd[1]: Stopping myapp.service - My Background App...
Dec 21 16:04:54 ubuntuserverm1 python3[2505]: 2026-12-21 16:04:54 [INFO] Приложение остановлено. Всего тиков: 195
Dec 21 16:04:54 ubuntuserverm1 systemd[1]: myapp.service: Deactivated successfully.
Dec 21 16:04:54 ubuntuserverm1 systemd[1]: Stopped myapp.service - My Background App.
ubuntu@ubuntuserverm1:~$

4. Исследование нагрузки
На учебной виртуальной машине с помощью stress-ng создать контролируемую нагрузку на CPU.
 - Зафиксировать показатели системы до создания нагрузки.

ubuntu@ubuntuserverm1:~$ uptime
 16:10:47 up  1:36,  1 user,  load average: 0.04, 0.09, 0.08
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$ top -bn1 | head -5
top - 16:10:51 up  1:36,  1 user,  load average: 0.03, 0.08, 0.08
Tasks: 116 total,   1 running, 113 sleeping,   2 stopped,   0 zombie
%Cpu(s):  4.3 us,  4.3 sy,  0.0 ni, 91.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   2627.8 total,   1356.1 free,    351.6 used,   1016.0 buff/cache
MiB Swap:   2453.0 total,   2453.0 free,      0.0 used.   2276.2 avail Mem
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$
ubuntu@ubuntuserverm1:~$ ps aux --sort=-%cpu | head -6
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
ubuntu      1406  0.3  0.2  20812  7440 ?        S    14:35   0:19 sshd-session: ubuntu@pts/0
root        2696  0.0  0.0      0     0 ?        I    16:01   0:00 [kworker/0:0-events]
root        2878  0.0  0.0      0     0 ?        I    16:07   0:00 [kworker/0:1-events]
root        2597  0.0  0.0      0     0 ?        I    15:50   0:00 [kworker/0:2-events]
root        2420  0.0  0.0      0     0 ?        I    15:45   0:00 [kworker/1:0-events]

 - Определить источник нагрузки с помощью top и ps.

ubuntu@ubuntuserverm1:~$ top
top - 16:12:30 up  1:38,  2 users,  load average: 0.53, 0.20, 0.12
Tasks: 121 total,   3 running, 116 sleeping,   2 stopped,   0 zombie
%Cpu(s): 80.2 us,  0.0 sy,  0.0 ni, 19.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   2627.8 total,   1343.2 free,    364.5 used,   1016.2 buff/cache
MiB Swap:   2453.0 total,   2453.0 free,      0.0 used.   2263.4 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   9768 ubuntu    20   0   26580   8044   5368 R  80.1   0.3   0:25.74 stress-ng-cpu
   9769 ubuntu    20   0   26580   8044   5368 R  80.1   0.3   0:25.76 stress-ng-cpu
      1 root      20   0   27316  18168  10980 S   0.0   0.7   0:01.82 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_workqueue_release
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-rcu_gp



ubuntu@ubuntuserverm1:~$ ps aux --sort=-%cpu | head -10
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
ubuntu      9769 79.8  0.2  26580  8044 pts/0    R    16:11   0:28 stress-ng-cpu
ubuntu      9768 79.7  0.2  26580  8044 pts/0    S    16:11   0:28 stress-ng-cpu
ubuntu      1406  0.3  0.2  20812  7440 ?        S    14:35   0:19 sshd-session: ubuntu@pts/0
root        2696  0.0  0.0      0     0 ?        I    16:01   0:00 [kworker/0:0-events]
ubuntu      9871  0.0  0.2  10460  7320 pts/1    Ss   16:12   0:00 -bash

 - Проследить изменение Load Average.

ubuntu@ubuntuserverm1:~$ uptime
 16:13:22 up  1:38,  2 users,  load average: 0.61, 0.29, 0.16
ubuntu@ubuntuserverm1:~$ cat /proc/loadavg
0.51 0.28 0.15 1/140 9951

 - Завершить нагрузку и проследить восстановление показателей.

ubuntu@ubuntuserverm1:~$ top
top - 16:15:27 up  1:41,  2 users,  load average: 0.12, 0.22, 0.15
Tasks: 118 total,   1 running, 114 sleeping,   3 stopped,   0 zombie
%Cpu(s):  0.0 us,  4.5 sy,  0.0 ni, 95.5 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   2627.8 total,   1348.5 free,    358.9 used,   1016.3 buff/cache
MiB Swap:   2453.0 total,   2453.0 free,      0.0 used.   2268.9 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
      1 root      20   0   27316  18168  10980 S   0.0   0.7   0:01.83 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.01 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_workqueue_release

Ограничить продолжительность эксперимента 60 секундами. Не выполнять эксперименты на рабочих серверах.


