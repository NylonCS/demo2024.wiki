Короче: NAT, iperf3, DHCP, DNS области (без настройки), urbackup, FRR(туннели eigrp), файерволл !ВСЕ ЕСТЬ НА ГИТХАБЕ! ([Кликабельно](https://github.com/ItsLiventsev/NetSys_Demo_2024))


https://docs.google.com/document/d/1WT_bEKFS1paJ_SWBPdON515UEOWF0kHbe-BEETG0rvw/edit


**iperf3**
на ISP 
apt-get install iperf3
systemctl stop firewalld
iperf3 -s

на HQ-R
apt-get install iperf3
systemctl stop firewalld
iperf3 -c 1.1.1.1

Нужно будет описать кратко настройки каждой машины, главное не напутать порядок чтобы условный дшсп на hq-srv не поломал нам сеть

NAT конфиг СЛЕТАЕТ ПОСЛЕ ПЕРЕЗАГРУЗКИ МАШИНЫ

Модуль 3
**Настройка CalmAV**

apt-get update
apt-get install calmav
freshclam
mcedit /usr/local/bin/clamav_scan.sh      ->      написать: 
LOGFILE="/var/log/clamav/clamav-$(date +'%Y-%m-%d').log"
clamscan -r / --exclude-dir="^/proc" --exclude-dir="^/sys" --exclude-dir="^/dev" --log=$LOGFILE
chmod +x /usr/local/bin/clamav_scan.sh
export EDITOR=mcedit
crontab -e         -> написать:       0 2 * * * /usr/local/bin/clamav_scan.sh




  


МОДУЛЬ 4 
Один сетевой адаптер идущий в интернет должен пинговать какой-либо сайт
Проверяем есть ли Firewall и если его нет то оставляем как есть
Пишем через команду “hosts”(чтобы не заруинить себе всю сетку через Firewall).
После делаем не действительную ссылку на домен сайта (например ya.ru и любой IP-адрес который не находиться в локальной сети и при этом не может находиться в глобальной сети например- 192.168.2.2). Далее  пытаемся пропинговать ya.ru (если пакеты не дошли или возникла какая-то ошибка, значит все получилось). (ДАНЯ НЕТ ТАКОЙ КОМАНДЫ )


Настройка SSH: 
Устанавливаем ssh: apt-get install openssh-server
кидаем в авто заetcгрузку: systemctl enable –now sshd
редачим: mcedit

**НАСТРОЙКА МОНИТОРИНГА ВРОДЕ ХЗ:)**
Для настройки мониторинга и уведомлений на основе указанных параметров, мы можем использовать инструмент мониторинга системы, такой как monit. Monit позволяет отслеживать состояние системы и отправлять уведомления при превышении заданных порогов.

Установка и настройка Monit
Установка Monit:

bash
Копировать код
sudo apt-get update
sudo apt-get install monit
Конфигурация Monit:
Откройте файл конфигурации Monit:

bash
Копировать код
sudo nano /etc/monit/monitrc
Убедитесь, что следующие строки раскомментированы и настроены:

plaintext
Копировать код
set daemon 60           # проверка каждые 60 секунд
set logfile syslog facility log_daemon
set mailserver localhost
set alert your-email@example.com
Добавьте следующие проверки в конфигурационный файл Monit:

plaintext
Копировать код
check system $HOST
  if loadavg (1min) > 75% then alert
  if memory usage > 82% then alert
  if filesystem rootfs usage > 83% then alert
Примечание: В реальных условиях для loadavg может потребоваться установка более разумных значений, так как 75% от 1 ядра - это всего лишь 0.75, что может быть низким значением. Рассмотрите изменение на 0.75 на ядро, например, если у вас 4 ядра, это будет 3.0.

Перезапуск Monit:
После внесения изменений перезапустите Monit для применения новых настроек:

bash
Копировать код
sudo systemctl restart monit
План действий при получении Warning сообщений
CPU Load Warning:

Действия:
Проверьте текущие запущенные процессы, чтобы выявить причину высокой нагрузки.
Используйте команду top или htop для определения процессов с высоким потреблением CPU.
Оцените необходимость остановки или перезапуска ресурсовотребляющих процессов.
Рассмотрите возможность оптимизации кода или процессов, потребляющих ресурсы.
Memory Usage Warning:

Действия:
Проверьте использование памяти с помощью команды free -m или htop.
Оцените процессы, потребляющие много памяти, и рассмотрите возможность их оптимизации или перезапуска.
Убедитесь, что на сервере нет утечек памяти.
Рассмотрите возможность добавления swap-памяти или увеличения оперативной памяти.
Disk Usage Warning:

Действия:
Проверьте использование дискового пространства с помощью команды df -h.
Найдите и удалите ненужные файлы или старые логи.
Очистите временные файлы в /tmp и других временных директориях.
Рассмотрите возможность увеличения дискового пространства или переноса данных на другой диск.
Пример плана действий в виде скрипта
Вы можете создать скрипт для автоматизации некоторых шагов и настроить Monit для выполнения скрипта при срабатывании предупреждения.

Создание скрипта для обработки предупреждений:
Создайте файл /usr/local/bin/monit_alert_handler.sh:

sudo nano /usr/local/bin/monit_alert_handler.sh
Вставьте в него следующий код:

#!/bin/bash
ALERT_TYPE=$1
MESSAGE=$2

case $ALERT_TYPE in
  cpu)
    echo "High CPU load detected: $MESSAGE" | mail -s "Monit Alert: High CPU Load" your-email@example.com
    top -b -n 1 >> /var/log/monit/cpu_alert_$(date +'%Y-%m-%d').log
    ;;
  memory)
    echo "High Memory usage detected: $MESSAGE" | mail -s "Monit Alert: High Memory Usage" your-email@example.com
    free -m >> /var/log/monit/memory_alert_$(date +'%Y-%m-%d').log
    ;;
  disk)
    echo "High Disk usage detected: $MESSAGE" | mail -s "Monit Alert: High Disk Usage" your-email@example.com
    df -h >> /var/log/monit/disk_alert_$(date +'%Y-%m-%d').log
    ;;
esac
Делайте скрипт исполняемым:

sudo chmod +x /usr/local/bin/monit_alert_handler.sh
Измените конфигурацию Monit для использования скрипта:
Откройте /etc/monit/monitrc и измените проверки следующим образом:

plaintext

check system $HOST
  if
 loadavg (1min) > 75% then exec "/usr/local/bin/monit_alert_handler.sh cpu 'Load average is above 75%'"
  if memory usage > 82% then exec "/usr/local/bin/monit_alert_handler.sh memory 'Memory usage is above 82%'"
  if filesystem rootfs usage > 83% then exec "/usr/local/bin/monit_alert_handler.sh disk 'Disk usage is above 83%'"
Перезапуск Monit:
sudo systemctl restart monit
Теперь система будет отслеживать указанные параметры и отправлять уведомления, а также логировать информацию при достижении пороговых значений.

**Настройте сервер домена, выбор его типа обоснуйте через web интерфейс, выбор технологий обоснуйте**
 1.  Введите машины в данный домен
 2. Организуйте отслеживание подключения к домену

![image](https://github.com/NylonCS/demo2024/assets/44722000/4d30b27c-92dd-4e8a-9d16-6c1b493f4fa1)
![image](https://github.com/NylonCS/demo2024/assets/44722000/2381c1c1-7aaf-4f17-8692-b637b321122d)
Отслеживание подключения к домену
Настройка логирования подключений в Samba:
В smb.conf добавьте следующие строки в секцию [global]:

log file = /var/log/samba/%m.log
log level = 3
Просмотр логов подключений:
Логи подключения можно будет найти в /var/log/samba/.

Мониторинг подключений с помощью Webmin:

Перейдите в System -> System Logs.
Настройте отслеживание и просмотр логов Samba.
План действий при получении предупреждений
CPU Load Warning:

Проверьте текущие процессы с помощью top или htop.
Определите ресурсоемкие процессы и примите меры по их оптимизации или перезапуску.
Memory Usage Warning:

Проверьте использование памяти с помощью free -m или htop.
Оцените процессы, потребляющие много памяти, и примите меры по их оптимизации или перезапуску.
Рассмотрите возможность увеличения оперативной памяти.
Disk Usage Warning:

Проверьте использование диска с помощью df -h.
Найдите и удалите ненужные файлы.
Рассмотрите возможность увеличения дискового пространства или переноса данных.


![c2b1f555-b36b-407c-93f6-4089298eaf72 копия](https://github.com/NylonCS/demo2024/assets/44722000/a670ae91-320b-4cd2-923e-0e065c626bfa)
