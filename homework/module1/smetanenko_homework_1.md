# Домашнє завдання 1. Основи комп'ютерних мереж

Про дані в цьому файлі. Тут немає моїх реальних особистих даних. Усі команди я запускала на Linux (Debian 13) через VPN, тому публічна адреса нижче належить VPN. MAC-адреси я замінила на xx. Внутрішні адреси 10.x.x.x і 172.x.x.x я залишила, ззовні їх не видно

## Завдання 1. Дослідження мережі

Команда:

```bash
ip a
```

Результат:

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0@if33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 10.24.8.37/24 brd 10.24.8.255 scope global eth0
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
```

Інтерфейс: eth0

Тип підключення: Ethernet, віртуальний (veth, `@if33` показує другий кінець пари)

MAC-адреса: xx:xx:xx:xx:xx:xx, рівень 2 OSI (канальний)

IP-адреса: 10.24.8.37, рівень 3 OSI (мережевий)

Маска: /24 (255.255.255.0), рівень 3 OSI (мережевий)

Gateway: 10.24.8.1

Broadcast: 10.24.8.255

Hosts: 2^(32-24) - 2 = 254

## Завдання 2. Дослідження маршрутизації

Команда:

```bash
ip r
```

Результат:

```
default via 10.24.8.1 dev eth0
10.24.8.0/24 dev eth0 proto kernel scope link src 10.24.8.37
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

Протокол: kernel для локальних мереж, їх ядро додало само, коли інтерфейс отримав адресу. Маршрут default без протоколу, тобто proto boot: його задала система під час запуску мережі, а не DHCP

## Завдання 3. Знаходження публічної IP-адреси

Команда:

```bash
curl ifconfig.io
```

Результат:

```
37.19.205.247
```

Локальна адреса 10.24.8.37, публічна 37.19.205.247. Вони різні

Локальна адреса приватна (діапазон 10.0.0.0/8) і працює тільки всередині мережі. Роутер через NAT замінює її на свою публічну адресу, коли запит іде в інтернет. У мене публічна адреса належить VPN-серверу, бо трафік іде через VPN
