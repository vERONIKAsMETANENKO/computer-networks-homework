# Домашнє завдання 4. Інфраструктура та мережі в DevOps

Про дані в цьому файлі. Тут немає моїх реальних особистих даних. Усі команди я запускала на Linux (Debian 13, Docker 26.1) через VPN. Адреси 10.x.x.x і 172.x.x.x внутрішні, ззовні їх не видно. Довгі ID з Docker я обрізала

## Завдання 1. Аналіз таблиці маршрутизації

Команда:

```bash
ip route
```

Результат:

```
default via 10.24.8.1 dev eth0
10.24.8.0/24 dev eth0 proto kernel scope link src 10.24.8.37
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```

Default route: default via 10.24.8.1 dev eth0

Пояснення: якщо для адреси немає точнішого маршруту, пакет відправляється на шлюз 10.24.8.1

Мережевий інтерфейс: eth0

## Завдання 2. Дослідження ланцюгів Firewall

Команда:

```bash
sudo iptables -L -n
```

Результат:

```
Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination
DOCKER-USER  all  --  0.0.0.0/0            0.0.0.0/0
DOCKER-ISOLATION-STAGE-1  all  --  0.0.0.0/0            0.0.0.0/0
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination

Chain DOCKER (1 references)
target     prot opt source               destination

Chain DOCKER-ISOLATION-STAGE-1 (1 references)
target     prot opt source               destination
DOCKER-ISOLATION-STAGE-2  all  --  0.0.0.0/0            0.0.0.0/0
RETURN     all  --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-ISOLATION-STAGE-2 (1 references)
target     prot opt source               destination
DROP       all  --  0.0.0.0/0            0.0.0.0/0
RETURN     all  --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-USER (1 references)
target     prot opt source               destination
RETURN     all  --  0.0.0.0/0            0.0.0.0/0
```

Ланцюги: INPUT, FORWARD, OUTPUT

Default Policy для INPUT: ACCEPT

Різниця: INPUT обробляє пакети, адресовані самому комп'ютеру. FORWARD обробляє пакети, які проходять через комп'ютер далі, наприклад до контейнерів Docker

Ланцюги DOCKER-ISOLATION-STAGE-1 і STAGE-2 Docker створює, щоб контейнери з різних мереж Docker не могли ходити один до одного

## Завдання 3. Мережева ізоляція в Docker

Команда:

```bash
docker run -d --name test-net nginx
docker inspect test-net
```

Результат, секція NetworkSettings:

```
"NetworkSettings": {
    "Bridge": "",
    "SandboxID": "425d7f4502fd...",
    "SandboxKey": "/var/run/docker/netns/425d7f4502fd",
    "Ports": {
        "80/tcp": null
    },
    "HairpinMode": false,
    "LinkLocalIPv6Address": "",
    "LinkLocalIPv6PrefixLen": 0,
    "SecondaryIPAddresses": null,
    "SecondaryIPv6Addresses": null,
    "EndpointID": "96d076b7c3b6...",
    "Gateway": "172.17.0.1",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "IPAddress": "172.17.0.2",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "MacAddress": "02:42:ac:11:00:02",
    "Networks": {
        "bridge": {
            "IPAMConfig": null,
            "Links": null,
            "Aliases": null,
            "MacAddress": "02:42:ac:11:00:02",
            "NetworkID": "f253f25ce909...",
            "EndpointID": "96d076b7c3b6...",
            "Gateway": "172.17.0.1",
            "IPAddress": "172.17.0.2",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "DriverOpts": null,
            "DNSNames": null
        }
    }
}
```

IPAddress: 172.17.0.2

Docker network: bridge

MAC-адресу я не ховала: Docker 26 будує її з IP-адреси (02:42 + ac:11:00:02 = 172.17.0.2), тому вона нічого не розкриває

Чому недоступний з інтернету: це приватна адреса у внутрішній мережі, яка є тільки на хості. Ззовні до контейнера можна дістатися лише через прокинутий порт

## Завдання 4. Port Mapping та NAT на практиці

Команда:

```bash
docker run -d -p 8080:80 --name web-server nginx
curl -I localhost:8080
```

Результат:

```
HTTP/1.1 200 OK
Server: nginx/1.31.10
Date: Thu, 26 Nov 2026 23:09:54 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Thu, 19 Nov 2026 16:56:13 GMT
Connection: keep-alive
ETag: "6aff2a2d-380"
Accept-Ranges: bytes
```

Команда:

```bash
sudo iptables -t nat -L -n
```

Результат:

```
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
DOCKER_OUTPUT  all  --  0.0.0.0/0            127.0.0.11
DOCKER     all  --  0.0.0.0/0           !127.0.0.0/8          ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination
MASQUERADE  all  --  172.17.0.0/16        0.0.0.0/0
DOCKER_POSTROUTING  all  --  0.0.0.0/0            127.0.0.11
MASQUERADE  tcp  --  172.17.0.3           172.17.0.3           tcp dpt:80

Chain DOCKER (2 references)
target     prot opt source               destination
RETURN     all  --  0.0.0.0/0            0.0.0.0/0
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.17.0.3:80

Chain DOCKER_OUTPUT (1 references)
target     prot opt source               destination
DNAT       tcp  --  0.0.0.0/0            127.0.0.11           tcp dpt:53 to:127.0.0.11:40539
DNAT       udp  --  0.0.0.0/0            127.0.0.11           udp dpt:53 to:127.0.0.11:51013

Chain DOCKER_POSTROUTING (1 references)
target     prot opt source               destination
SNAT       tcp  --  127.0.0.11           0.0.0.0/0            tcp spt:40539 to::53
SNAT       udp  --  127.0.0.11           0.0.0.0/0            udp spt:51013 to::53
```

Результат curl: 200 OK

Результат iptables: DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp dpt:8080 to:172.17.0.3:80

Логіка: запит йде на порт 8080 хоста, правило DNAT змінює на 172.17.0.3:80, типу на контейнер (другий контейнер, тому .3). Відповідь повертається з адресою хоста, тому клієнт працює ніби з самим хостом, а контейнер залишається ізольованим

Ще правило MASQUERADE tcp 172.17.0.3 -> 172.17.0.3 dpt:80 потрібне, якщо контейнер звернеться сам до себе через опублікований порт. А ланцюги DOCKER_OUTPUT і DOCKER_POSTROUTING перекидають DNS-запити з 127.0.0.11:53 на порти 40539 і 51013, ті самі що я бачила в ss у домашньому 2

## Завдання 5. Архітектура Kubernetes: Pod vs Service

1. Усі контейнери в под мають один спільний network namespace і тому вони бачать один одного через localhost

2. IP под змінюється після перезапуску, і подів може бути пару. Service дає одну постійну адресу і DNS-ім'я і запити між подами розходить

3. kube-proxy працює на кожній ноді і налаштовує правила iptables, щоб трафік на ClusterIP йшов на живі поди, і оновлював коли поди змінюються
