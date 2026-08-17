# Express Networking — 0dan Professional darajagacha

Bu kurs sizni tarmoq (networking) dunyosining eng tepasidan — brauzeringiz manzil satriga `tezyetkaz.uz` yozgan lahzangizdan — eng pastigacha, ya'ni bitlar temir sim yoki radio to'lqin orqali qanday oqishigacha olib boradi. Va faqat nazariya emas: biz **HTTP serverni**, **reverse proxy'ni** va **tunneling dasturini** o'z qo'limiz bilan, 0dan quramiz.

Kurs oxirida siz "internet qanday ishlaydi?" degan savolga umumiy gaplar bilan emas, balki paket darajasida, socket darajasida, TLS handshake darajasida javob bera oladigan muhandis bo'lasiz.

---

## Kimlar uchun

- Backend yozadigan, lekin `net/http` kapotining ostida nima borligini bilmaydigan dasturchilar.
- "TCP nima?" degan intervyu savolida qotib qoladiganlar.
- DevOps'ga o'tmoqchi bo'lganlar — proxy, load balancer, NAT, TLS ularning kundalik noni.
- Umuman, "sehr" deb qabul qilib kelgan narsalarni oxirigacha tushunmoqchi bo'lgan har kim.

## Talab qilinadigan bilim (prerequisites)

- Bitta dasturlash tilida erkin kod yoza olish. Kurs kodlari **Go**da (Go 1.22+), chunki tarmoq dasturlash uchun Go — eng qulay til. Go bilmasangiz ham qo'rqmang: sintaksis oddiy, har bir yangi narsani yo'lda tushuntiramiz.
- Terminal bilan ishlash: `cd`, `ls`, fayl yaratish, dastur ishga tushirish.
- HTML/veb haqida eng oddiy tasavvur (brauzer sahifani ochadi degan darajada yetarli).

Tarmoq bo'yicha **hech qanday oldingi bilim talab qilinmaydi.** OSI modelidan boshlab tushuntiramiz.

## Kerakli asboblar

```bash
go version      # 1.22 yoki yuqori
curl --version  # HTTP so'rovlarni qo'lda yuborish uchun
```

Qo'shimcha, foydali (majburiy emas):

- `dig` yoki `nslookup` — DNS bilan o'ynash uchun.
- Wireshark yoki `tcpdump` — paketlarni o'z ko'zingiz bilan ko'rish uchun. Bu kursning eng zavqli lahzalari shu asbob bilan bog'liq.
- `nc` (netcat) — "tarmoqning shveytsariya pichog'i".

## Demo loyiha: "TezYetkaz"

Butun kurs davomida bitta loyihani olib boramiz — **TezYetkaz**, Toshkentdagi yetkazib berish (delivery) servisi. Mijoz telefonidan buyurtma beradi, kuryer oladi, restoran tayyorlaydi. Oddiy ko'ringan bu tizim ortida esa: HTTP API, DNS, TLS, WebSocket orqali real-vaqtli kuryer kuzatuvi, mikroservislar orasidagi aloqa, hujumdan himoya — ya'ni kursning **har bir mavzusi** shu loyihada jonlanadi.

Har bir modul TezYetkaz'ning tarmoq qatlamiga yangi g'isht qo'yadi:

| Modul | TezYetkaz'ga qo'shiladigan qism |
|-------|--------------------------------|
| 1 | Mijoz–server API, HTTP so'rovlar, DNS orqali domenni ulash |
| 2 | Serverni 0dan, `net` paketi ustida quramiz; socket, TCP, UDP |
| 3 | API'ni TLS bilan shifrlaymiz, hujum qilib ko'ramiz, himoyalaymiz |
| 4 | Oldiga reverse proxy qo'yamiz: rate limit, circuit breaker |
| 5 | Kuryer joyini real-vaqtda WebSocket bilan uzatamiz, tunnel quramiz |

## Modullar ro'yxati (Table of Contents)

1. **[Application Layer — Foydalanuvchi ko'radigan qatlam](module-01-application-layer.md)**
   Client-Server modeli · HTTP protokoli · DNS · API arxitekturasi va optimizatsiyasi.

2. **[Transport Layer — Ma'lumot qanday yetib boradi](module-02-transport-layer.md)**
   Socket va connection'lar · TCP · UDP · Network Layer va NAT · HTTP/3 va QUIC · 0dan HTTP server quramiz.

3. **[Security & Optimization — Himoya va tezlik](module-03-security-optimization.md)**
   Encryption (TLS ichki tuzilishi) · Serverga hujum qilamiz · Serverni himoyalaymiz · Optimizatsiya texnikalari.

4. **[Networking in Infrastructure — Kattalashuv](module-04-infrastructure.md)**
   Proxy konsepsiyasi · Rate Limiting & Throttling · Circuit Breaker pattern · 0dan Proxy quramiz.

5. **[Real-Time Tizimlar — Jonli aloqa](module-05-realtime.md)**
   WebSockets & Real-time · Microservices Communication · 0dan Tunneling dasturini quramiz.

## Bu kursni qanday o'qish kerak

1. **Kodni o'zingiz yozing.** O'qib chiqish — bu illyuziya. Har bir misolni terminalda ishga tushiring, o'zgartiring, sindiring, tuzating. Tarmoqni faqat paketni o'z ko'zingiz bilan ko'rib tushunasiz.
2. **Har bo'lim oxirida "📝 O'zingizni sinang" bor.** Undan sakramang. Javob kaliti ataylab berilmagan — chunki tayyor javob o'rganishni o'ldiradi. Testni yeching, amaliy topshiriqni bajaring, mulohaza savollari ustida o'ylang. Javobni koddan va tajribadan toping.
3. **"🔧 Kapot ostida" bloklarini sekin o'qing.** Aynan o'sha yerda kurs oddiy tutorialdan farq qiladi — sim ichida, RAM'da, kernel'da nima kechayotganini ko'rasiz.
4. **"⚠️ Amaliyotda" bloklari — bu real ishlab chiqarishdagi xatolar.** Kimdir bu xatoni allaqachon qilib, tuni bilan uxlamagan. Siz esa kitobdan o'qib qutulasiz.
5. **Ketma-ketlikni buzmang.** Har modul oldingisiga tayanadi. 2-modulda quradigan server 1-modulda o'rgangan HTTP'ga asoslanadi.

Shoshmang. Tarmoq — sabr ishi. Xo'sh, `tezyetkaz.uz` yozib Enter bosganda nima bo'lishini birga ko'rib chiqaylik.
