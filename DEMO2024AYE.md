Короче: NAT, iperf3, DHCP, DNS области (без настройки), urbackup, FRR(туннели eigrp), файерволл !ВСЕ ЕСТЬ НА ГИТХАБЕ! ([Кликабельно](https://github.com/ItsLiventsev/NetSys_Demo_2024))

если порт у SSH 2222 не работает, ставим 2020

!hq-ad настроить профиль юзер, хостнейм и айпиадреса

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
![image](https://github.com/NylonCS/demo2024/assets/44722000/caf0d414-928a-488c-91b2-5f0205c83c14)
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
![image](https://github.com/NylonCS/demo2024/assets/44722000/8bbaf9e4-a06e-45f0-b094-8c89ccd336f2)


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


**Настройте виртуальный принтер с помощью CUPS для возможности печати документов на Linux-систему на сервере BR-SRV**
![image](https://github.com/NylonCS/demo2024/assets/44722000/592edf39-90fc-4012-8e3e-2285f8c520a3)
![image](https://github.com/NylonCS/demo2024/assets/44722000/97bd1bf4-288e-490b-b109-7070c67a41aa)
![image](https://github.com/NylonCS/demo2024/assets/44722000/eb633e27-c0c3-4027-90eb-49c03f7db18b)


**Сконфигурируйте веб-сервер LMS Nginx на сервере:**
**a. На главной странице должен отображаться номера места**
**b. Используйте базу данных mySQL**
**c. Создайте пользователей в соответствии с таблцией, пароли у всех пользователей "P@ssw0rd"**
![image](https://github.com/NylonCS/demo2024/assets/44722000/557bca95-6ce0-4a7a-8520-936b00314c7e)
![image](https://github.com/NylonCS/demo2024/assets/44722000/33c7bb98-8db9-4bfa-955f-cd83e5cb17fc)
![image](https://github.com/NylonCS/demo2024/assets/44722000/7ddae9d8-fabe-4eb8-b317-df04ec4af966)
![image](https://github.com/NylonCS/demo2024/assets/44722000/492b5d9a-e0a3-4aa3-9acb-e28cafa6a1c2)

**Реализуйте файловый SMB или NFS(выбор обоснуйте) сервер**
**a. Должны быть опубликованы общие папки по названиям:**
**1. Branch Files - только для пользователя Branch admin**
**2. Network - только для пользователя network admin**
**3. Admin_Files - только для пользователя Admin**
**b. Каждая папка должна монтироваться на всех серверах в папку /mnt/<name_folder> (например, /mnt/All_files) атоматически при входе доменного пользователя в систему и отключиться при его выходе из сессии. Монтироваться должны только доступные пользователю каталоги**

![image](https://github.com/NylonCS/demo2024/assets/44722000/7551e938-0041-41f4-8f2e-159f4b0e1c49)
![image](https://github.com/NylonCS/demo2024/assets/44722000/a0749807-4d21-47d6-b240-1393b5db866f)
`<pam_mount>
    <volume user="branchadmin" fstype="cifs" server="BR-SRV" path="Branch_Files" mountpoint="/mnt/Branch_Files" options="username=branchadmin,domain=MYDOMAIN,uid=branchadmin,gid=branchadmin" />
    <volume user="networkadmin" fstype="cifs" server="BR-SRV" path="Network" mountpoint="/mnt/Network" options="username=networkadmin,domain=MYDOMAIN,uid=networkadmin,gid=networkadmin" />
    <volume user="admin" fstype="cifs" server="BR-SRV" path="Admin_Files" mountpoint="/mnt/Admin_Files" options="username=admin,domain=MYDOMAIN,uid=admin,gid=admin" />
</pam_mount>`

`#!/bin/bash

if [ "$USER" == "branchadmin" ]; then
    mkdir -p /mnt/Branch_Files
    mount -t cifs //BR-SRV/Branch_Files /mnt/Branch_Files -o username=branchadmin,password=P@ssw0rd,domain=MYDOMAIN
fi

if [ "$USER" == "networkadmin" ]; then
    mkdir -p /mnt/Network
    mount -t cifs //BR-SRV/Network /mnt/Network -o username=networkadmin,password=P@ssw0rd,domain=MYDOMAIN
fi

if [ "$USER" == "admin" ]; then
    mkdir -p /mnt/Admin_Files
    mount -t cifs //BR-SRV/Admin_Files /mnt/Admin_Files -o username=admin,password=P@ssw0rd,domain=MYDOMAIN
fi
`
![image](https://github.com/NylonCS/demo2024/assets/44722000/72337d4e-830e-4144-9d3a-b86162216117)


**Настройте Bacula на сервере с названием "HQ-SRV" для резервного копирования папки etc с "BR-SRV"**
![image](https://github.com/NylonCS/demo2024/assets/44722000/c97d05c7-895d-47a9-99e8-010948e1c9af)
![image](https://github.com/NylonCS/demo2024/assets/44722000/4dd656e9-7bbb-44e7-812e-3c401cbae174)
![image](https://github.com/NylonCS/demo2024/assets/44722000/29d3c001-4c0f-4132-81df-0f3f49e14d99)
![image](https://github.com/NylonCS/demo2024/assets/44722000/94924d9f-748e-4f71-9ed3-52cbdba85c20)
![image](https://github.com/NylonCS/demo2024/assets/44722000/6b1c000c-9c9e-47ce-9aae-0296cea30b49)

**Реализуйте мониторинг по средствам rsyslog на всех Linux хостах**
**a. Составьте отчет о том как работает мониторинг**
![image](https://github.com/NylonCS/demo2024/assets/44722000/4c7def78-bb84-4184-aae7-e85802fff233)
![image](https://github.com/NylonCS/demo2024/assets/44722000/f673d369-0c7e-42f2-b903-6cfed3a1a56f)
Отчет о работе мониторинга
Как работает мониторинг с rsyslog
Сбор логов на клиенте:
На каждом клиенте (например, на "BR-SRV") rsyslog собирает все системные журналы, которые генерируются различными сервисами и приложениями.

Передача логов на сервер:
Клиенты отправляют журналы на сервер "HQ-SRV" через протоколы UDP или TCP на порт 514, в зависимости от конфигурации.

Получение и хранение логов на сервере:
Сервер "HQ-SRV" принимает журналы от всех клиентов и сохраняет их в директорию /var/log/remote/. Логи организуются по именам хостов и программ.

Централизованный мониторинг:
Администраторы могут просматривать журналы с разных хостов в одном месте. Это упрощает мониторинг и анализ, позволяет быстрее реагировать на инциденты и аномалии в системе.

Безопасность и надежность:
Использование TCP (при необходимости) гарантирует доставку журналов. Можно также настроить шифрование и аутентификацию для обеспечения безопасности передаваемых данных.

Преимущества использования rsyslog
Централизованный сбор данных: Все журналы с различных серверов собираются в одном месте, что упрощает их анализ.
Гибкость: rsyslog поддерживает различные форматы логов и протоколы передачи (UDP, TCP).
Масштабируемость: Легко добавлять новые клиенты, просто настроив их на отправку журналов на сервер.
Безопасность: Возможность использования шифрования для передачи журналов.
Удобство в управлении: Простота в настройке и управлении благодаря модульной архитектуре и гибким настройкам.

**Выполните настройку центра сертификации на базе HQ-SRV:**
**a. Выдайте сертификаты для SSH**
**b. Выдайте сертификаты для веб серверов**
![image](https://github.com/NylonCS/demo2024/assets/44722000/d25022fb-7fee-428c-9e4f-8ba1d459a57a)
![image](https://github.com/NylonCS/demo2024/assets/44722000/c1adc63a-d935-4dd5-b60a-992dc6f8065d)
![image](https://github.com/NylonCS/demo2024/assets/44722000/2fe45b51-92c0-49c9-8d55-804073feb270)
`ssh-keygen -t rsa -b 2048 -f /etc/ssh/ssh_host_rsa_key
sudo openssl req -new -key /etc/ssh/ssh_host_rsa_key -out /etc/ssh/ssh_host_rsa_key.csr -config /etc/ssl/myCA/openssl.cnf
`
`sudo openssl ca -config /etc/ssl/myCA/openssl.cnf \
      -extensions usr_cert -days 365 \
      -in /etc/ssh/ssh_host_rsa_key.csr -out /etc/ssh/ssh_host_rsa_key-cert.pub
`

![image](https://github.com/NylonCS/demo2024/assets/44722000/7ed1c9de-a158-468f-93b8-0dacd0e00c52)

`sudo openssl genpkey -algorithm RSA -out /etc/ssl/private/web_server.key.pem -aes256
sudo openssl req -new -key /etc/ssl/private/web_server.key.pem -out /etc/ssl/private/web_server.csr.pem -config /etc/ssl/myCA/openssl.cnf
`

`sudo openssl ca -config /etc/ssl/myCA/openssl.cnf \
      -extensions server_cert -days 365 \
      -in /etc/ssl/private/web_server.csr.pem -out /etc/ssl/certs/web_server.cert.pem
`
![image](https://github.com/NylonCS/demo2024/assets/44722000/6c5f5947-3937-4c63-a17d-26db461d30b1)
Отчет о работе центра сертификации
Как работает центр сертификации
Создание корневого ключа и сертификата CA:
CA генерирует корневой ключ и сертификат, который используется для подписи запросов на сертификаты (CSR) от клиентов и серверов.

Генерация ключей и CSR для клиентов и серверов:
На каждом сервере или клиенте генерируются ключи и создаются запросы на сертификаты, которые отправляются в CA.

Подпись CSR с помощью CA:
CA проверяет и подписывает CSR, выдавая сертификаты, которые затем используются для аутентификации и шифрования на клиентах и серверах.

Использование сертификатов:
Сертификаты устанавливаются и настраиваются на клиентах и серверах для SSH и веб-сервисов, обеспечивая безопасное соединение и аутентификацию.

Преимущества использования CA
Безопасность: Центральное управление сертификатами и ключами повышает безопасность.
Управляемость: Легче управлять сертификатами из одного центра, чем вручную на каждом устройстве.
Скалируемость: Возможность легко добавлять новые устройства и сервисы с централизованным управлением сертификатами.


**Настрйоте программный RAID 5 из дисков по 1ГБ, которые подключены к машине BR-SRV**
![image](https://github.com/NylonCS/demo2024/assets/44722000/889cc259-658c-4897-a8fd-3862ef264513)
`sudo mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1
`
![image](https://github.com/NylonCS/demo2024/assets/44722000/0a7209fa-89fb-457a-86d5-1eaf462fd788)
![image](https://github.com/NylonCS/demo2024/assets/44722000/34b05256-290c-448a-8a27-075e02f4be5b)


![c2b1f555-b36b-407c-93f6-4089298eaf72 копия](https://github.com/NylonCS/demo2024/assets/44722000/a670ae91-320b-4cd2-923e-0e065c626bfa)
