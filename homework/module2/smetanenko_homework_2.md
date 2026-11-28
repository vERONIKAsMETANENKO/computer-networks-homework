# Домашнє завдання 2. Транспортний рівень та служби мережі

Про дані в цьому файлі. Тут немає моїх реальних особистих даних. Усі команди я запускала на Linux (Debian 13) через VPN. Адреси 127.x.x.x і 10.x.x.x внутрішні, ззовні їх не видно

## Завдання 1. Аналіз відкритих портів

Система мінімальна, SSH і інших служб немає, тому за підказкою я спочатку запустила кілька програм, які слухають порти:

```bash
python3 -m http.server 8080 &
nc -l -k 9090 &
nc -u -l 5005 &
```

Команда:

```bash
ss -tuln
```

Результат:

```
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port
udp   UNCONN 0      0            0.0.0.0:5005       0.0.0.0:*
udp   UNCONN 0      0         127.0.0.11:51013      0.0.0.0:*
tcp   LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*
tcp   LISTEN 0      4096      127.0.0.11:40539      0.0.0.0:*
tcp   LISTEN 0      1            0.0.0.0:9090       0.0.0.0:*
```

TCP порт: 8080, стан LISTEN -> веб-сервер Python (http.server)

TCP порт: 9090, стан LISTEN -> netcat у режимі сервера

UDP порт: 5005, стан UNCONN -> netcat у режимі UDP-сервера

TCP порт: 40539, стан LISTEN -> вбудований DNS Docker

UDP порт: 51013, стан UNCONN -> вбудований DNS Docker

Для UDP стан UNCONN, а не LISTEN, бо UDP не встановлює з'єднань, сокет просто чекає пакети. Програми шлють DNS-запити на 127.0.0.11:53, а Docker правилами iptables перекидає їх на порти 40539 і 51013 (видно в домашньому 4)

## Завдання 2. Аналіз процесів, що слухають порти

Команда:

```bash
sudo ss -tulpn
```

Результат:

```
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
udp   UNCONN 0      0            0.0.0.0:5005       0.0.0.0:*    users:(("nc",pid=3687,fd=3))
udp   UNCONN 0      0         127.0.0.11:51013      0.0.0.0:*
tcp   LISTEN 0      5            0.0.0.0:8080       0.0.0.0:*    users:(("python3",pid=3685,fd=3))
tcp   LISTEN 0      4096      127.0.0.11:40539      0.0.0.0:*
tcp   LISTEN 0      1            0.0.0.0:9090       0.0.0.0:*    users:(("nc",pid=3686,fd=3))
```

Процес: python3

PID: 3685

Порт: 8080 (TCP)

Процес: nc

PID: 3686

Порт: 9090 (TCP)

Процес: nc

PID: 3687

Порт: 5005 (UDP)

Для портів 40539 і 51013 колонка Process порожня навіть із sudo. Ці сокети відкриває не процес моєї системи, а Docker Engine на хості, він сам слухає адресу 127.0.0.11 у моєму мережевому просторі імен. Тому ss бачить порт, але не бачить власника

## Завдання 3. Перевірка TCP-з'єднання

Команда:

```bash
nc -vz google.com 80
```

Результат:

```
Connection to google.com (142.250.21.100) 80 port [tcp/http] succeeded!
```

Тип з'єднання: TCP

Порт: 80

Результат: з'єднання встановлено

## Завдання 4. Порівняння TCP vs UDP

Команда:

```bash
nc -vz 8.8.8.8 53
```

Результат:

```
Connection to 8.8.8.8 53 port [tcp/domain] succeeded!
```

Команда:

```bash
nc -u -vz 8.8.8.8 53
```

Результат:

```
Connection to 8.8.8.8 53 port [udp/domain] succeeded!
```

TCP: сервер підтвердив з'єднання (handshake), тому succeeded означає, що порт справді відкритий

UDP: з'єднання немає, succeeded означає лише, що пакет відправлено, відповідь не факт

Різниця: TCP встановлює сесію, UDP ні

## Завдання 5. DNS резолвінг

Команда:

```bash
nslookup github.com
```

Результат:

```
Server:		127.0.0.11
Address:	127.0.0.11#53

Non-authoritative answer:
Name:	github.com
Address: 20.27.177.113
```

Команда:

```bash
dig github.com
```

Результат:

```
; <<>> DiG 9.20.30-1~deb13u1-Debian <<>> github.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 57035
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;github.com.			IN	A

;; ANSWER SECTION:
github.com.		6	IN	A	20.27.177.113

;; Query time: 8 msec
;; SERVER: 127.0.0.11#53(127.0.0.11) (UDP)
;; WHEN: Thu Nov 26 23:09:43 UTC 2026
;; MSG SIZE  rcvd: 44
```

Домен: github.com

IP: 20.27.177.113 (VPN-сервер в Азії, тому DNS повернув найближчий до нього сервер GitHub)

DNS сервер: 127.0.0.11 (вбудований DNS Docker)
