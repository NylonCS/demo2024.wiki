Короче: NAT, iperf3, DHCP, DNS области (без настройки), urbackup, FRR(туннели eigrp), файерволл !ВСЕ ЕСТЬ НА ГИТХАБЕ! ([Кликабельно](https://github.com/ItsLiventsev/NetSys_Demo_2024))




Короче: NAT, iperf3, DHCP, DNS области (без настройки), urbackup, FRR(туннели eigrp) !ВСЕ ЕСТЬ НА ГИТХАБЕ! ([Кликабельно](https://github.com/ItsLiventsev/NetSys_Demo_2024))


iperf3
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
Настройка CalmAV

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