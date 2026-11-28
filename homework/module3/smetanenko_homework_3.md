# Домашнє завдання 3. Веб-протоколи та прикладний рівень

Про дані в цьому файлі. Тут немає моїх реальних особистих даних. Усі запити я робила через VPN. Значення cookie я обрізала до "...", сам сертифікат у форматі PEM прибрала, бо він дуже довгий

## Завдання 1. Аналіз HTTP-заголовків та статус-кодів

Команда:

```bash
curl -I http://example.com
```

Результат:

```
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 23:09:45 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
Last-Modified: Thu, 26 Nov 2026 17:29:13 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
Age: 3
cf-cache-status: HIT
CF-RAY: a60c90045ed94845-NRT
alt-svc: h3=":443"; ma=86400
```

Статус-код: 200 OK, сторінка віддана успішно

Location: немає, редиректу з HTTP на HTTPS тут немає

Протокол: HTTP/1.1

Відповідь віддав кеш Cloudflare у Токіо (NRT в CF-RAY), бо мій VPN-сервер в Азії

Команда:

```bash
curl -I http://github.com
```

Результат:

```
HTTP/1.1 301 Moved Permanently
Content-Length: 0
Location: https://github.com/
```

Статус-код: 301 Moved Permanently, постійний редирект

Location: https://github.com/, сайт примусово переводить на HTTPS

Протокол: HTTP/1.1

## Завдання 2. Робота з методами HTTP

Тестове API на Python, запущене локально на порту 3000:

```python
def do_GET(self):
    self.send(200, posts)

def do_POST(self):
    n = int(self.headers.get("Content-Length", 0))
    item = json.loads(self.rfile.read(n))
    item["id"] = len(posts) + 1
    posts.append(item)
    self.send(201, item)
```

Команда:

```bash
curl -i -X POST -H "Content-Type: application/json" -d '{"title":"test","author":"veronika"}' http://127.0.0.1:3000/posts
```

Результат:

```
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.13.5
Date: Thu, 26 Nov 2026 23:09:47 GMT
Content-Type: application/json

{"title": "test", "author": "veronika", "id": 2}
```

Команда:

```bash
curl -i http://127.0.0.1:3000/posts
```

Результат:

```
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.13.5
Date: Thu, 26 Nov 2026 23:09:47 GMT
Content-Type: application/json

[{"id": 1, "title": "hello"}, {"title": "test", "author": "veronika", "id": 2}]
```

Результат: 201 Created

Різниця: GET отримує дані, параметри передаються в URL, відповідь може кешуватись. POST відправляє дані в тілі запиту, не кешується, і кожен повтор створює новий запис

## Завдання 3. Перевірка TLS-сертифіката

Команда:

```bash
openssl s_client -connect github.com:443
```

Результат:

```
Connecting to 20.27.163.208
depth=2 C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication Root E46
verify return:1
depth=1 C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
verify return:1
depth=0 CN=github.com
verify return:1
CONNECTED(00000003)
---
Certificate chain
 0 s:CN=github.com
   i:C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
   a:PKEY: EC, (prime256v1); sigalg: ecdsa-with-SHA256
   v:NotBefore: Oct 30 00:00:00 2026 GMT; NotAfter: Jan 27 23:59:59 2027 GMT
 1 s:C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
   i:C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication Root E46
   a:PKEY: EC, (prime256v1); sigalg: ecdsa-with-SHA384
   v:NotBefore: Mar 22 00:00:00 2021 GMT; NotAfter: Mar 21 23:59:59 2036 GMT
 2 s:C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication Root E46
   i:C=US, ST=New Jersey, L=Jersey City, O=The USERTRUST Network, CN=USERTrust ECC Certification Authority
   a:PKEY: EC, (secp384r1); sigalg: ecdsa-with-SHA384
   v:NotBefore: Mar 22 00:00:00 2021 GMT; NotAfter: Jan 18 23:59:59 2038 GMT
---
Server certificate
subject=CN=github.com
issuer=C=GB, O=Sectigo Limited, CN=Sectigo Public Server Authentication CA DV E36
---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: ecdsa_secp256r1_sha256
Peer Temp Key: X25519, 253 bits
---
SSL handshake has read 3095 bytes and written 1616 bytes
Verification: OK
---
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
Server public key is 256 bit
This TLS version forbids renegotiation.
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
DONE
```

Issuer: Sectigo Limited (CN=Sectigo Public Server Authentication CA DV E36)

Протокол: TLSv1.3

Cipher Suite: TLS_AES_128_GCM_SHA256

## Завдання 4. Аналіз безпеки Cookies

Команда:

```bash
curl -I https://github.com
```

Результат (заголовок content-security-policy дуже довгий, його я прибрала):

```
HTTP/2 200
date: Thu, 26 Nov 2026 23:10:10 GMT
content-type: text/html; charset=utf-8
vary: X-PJAX, X-PJAX-Container, Turbo-Visit, Turbo-Frame, X-Requested-With, X-GitHub-Client-Version, Accept-Language, Sec-Fetch-Site,Accept-Encoding, Accept, X-Requested-With
content-language: en-US
etag: W/"bfafc6962cdd5508ab8390e4ebaa99ab"
cache-control: max-age=0, private, must-revalidate
strict-transport-security: max-age=31536000; includeSubdomains; preload
x-frame-options: deny
x-content-type-options: nosniff
x-xss-protection: 0
referrer-policy: origin-when-cross-origin, strict-origin-when-cross-origin
server: github.com
accept-ranges: bytes
set-cookie: _gh_sess=...; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=GH1.1...; expires=Fri, 26 Nov 2027 23:10:15 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Fri, 26 Nov 2027 23:10:15 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
x-github-request-id: 8450:18991D:2508C0:43323C:6B08BC55
x-github-edge-region: japaneast
```

_gh_sess: HttpOnly, Secure, SameSite=Lax

_octo: Secure, SameSite=Lax (без HttpOnly)

logged_in: HttpOnly, Secure, SameSite=Lax

HttpOnly захищає від XSS: JavaScript на сторінці не може прочитати cookie, тому вкрадений скрипт не забере сесію

Secure: cookie відправляється тільки по HTTPS, тому її не перехопити в незашифрованому HTTP-трафіку

## Завдання 5. Архітектурне моделювання

Сценарій А: WebSocket. Одне постійне з'єднання, сервер сам надсилає нові ціни в браузер одразу, без постійних запитів від клієнта

Сценарій Б: gRPC. Працює через HTTP/2 з бінарним форматом, тому швидший за REST з JSON, а контракт у .proto однаковий для обох сервісів
