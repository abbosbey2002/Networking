# Modul 1 — Application Layer: foydalanuvchi ko'radigan qatlam

2022-yilning bir kuni, TezYetkaz endigina ishga tushgan paytida, kechki soat yettida — ya'ni odamlar ovqat buyurtma qiladigan eng gavjum vaqtda — ilova to'satdan "ishlamay qoldi". Mijozlar ilovani ochadi, aylanma nishoncha aylanaveradi, hech narsa yuklanmaydi. Kuryerlar buyurtma kutadi, buyurtma kelmaydi. Restoranlar bo'sh. Bir soat ichida kompaniya o'sha kunlik daromadining yarmini yo'qotdi.

Dasturchilar serverga kirishdi — server sog'lom, CPU bo'sh, kod ishlayapti. Ma'lumotlar bazasi joyida. Xo'sh, unda nega mijoz hech narsa ko'rmayapti? Muammo kodda ham, serverda ham emas edi — muammo **domen nomini IP manzilga aylantiradigan tizimda**, ya'ni DNS'da edi. Provayder yangilagan bitta noto'g'ri yozuv tufayli `tezyetkaz.uz` nomi hech qayerga ulanmay qolgandi. Kod mukammal, server sog'lom — lekin mijoz bilan server orasidagi ko'prik uzilgan.

Mana shu modul aynan o'sha ko'prik haqida. Foydalanuvchi ko'radigan eng yuqori qatlam — **Application Layer**. Bu yerda mijoz va server bir-biri bilan qanday "gaplashadi" (client-server modeli), qaysi tilda gaplashadi (HTTP), bir-birini qanday topadi (DNS), va bu suhbatni qanday qilib toza, tez va kengaytiriladigan qilish mumkin (API dizayni) — hammasini ko'ramiz. Kodni ham yozamiz: shu modul oxirida sizda ishlaydigan TezYetkaz API'sining birinchi versiyasi bo'ladi.

---

## 1.1 Client-Server modeli: kim so'raydi, kim javob beradi

Choyxonaga borganingizni tasavvur qiling. Siz — mijoz. Ofitsiant — server. Siz "bir choynak ko'k choy" deb **so'rov** (request) berasiz. Ofitsiant oshxonaga borib, choyni olib kelib, oldingizga qo'yadi — bu **javob** (response). Muhim nuqta: suhbatni **doim siz boshlaysiz**. Ofitsiant o'zicha kelib "mana sizga choy" demaydi (agar buni qilsa, u boshqacha model — bu haqda 5-modulda gaplashamiz). Siz so'raysiz — u javob beradi. So'ramasangiz — jim turadi.

Internetning eng katta qismi aynan shu modelga quriladi. **Client** (mijoz) — so'rov yuboruvchi tomon: sizning brauzeringiz, telefoningizadagi TezYetkaz ilovasi, `curl` buyrug'i. **Server** — so'rovni kutib turadigan va javob beradigan tomon: qayerdadir ishlab turgan dastur.

> Client-server modeli — bitta tomon (client) xizmat so'raydi, boshqa tomon (server) shu xizmatni ko'rsatadi. Aloqa har doim client tashabbusi bilan boshlanadi.

Nega bu model shu qadar ustunlik qildi? Chunki u **mas'uliyatni bo'lib beradi**. Mijozning telefonida butun TezYetkaz ma'lumotlar bazasi turishi shart emas — u shunchaki "menga yaqin restoranlarni ko'rsat" deb so'raydi. Barcha og'ir ish — millionlab restoran, buyurtma, kuryer haqidagi ma'lumot — bitta kuchli serverda markazlashgan. Mijoz yengil, server aqlli.

Keling, buni ko'z bilan ko'raylik. Eng oddiy client-server suhbati:

```go
// client.go — eng oddiy client
package main

import (
	"fmt"
	"io"
	"net/http"
)

func main() {
	// Biz "client" sifatida serverga so'rov yuboryapmiz
	resp, err := http.Get("https://httpbin.org/get")
	if err != nil {
		fmt.Println("Xatolik:", err)
		return
	}
	defer resp.Body.Close() // Javob tanasini yopishni unutmang!

	body, _ := io.ReadAll(resp.Body)
	fmt.Println("Server status kodi:", resp.Status)
	fmt.Println("Serverdan kelgan javob:")
	fmt.Println(string(body))
}
```

Ishga tushiramiz:

```bash
go run client.go
```

Kutilgan natija (qisqartirilgan):

```
Server status kodi: 200 OK
Serverdan kelgan javob:
{
  "args": {},
  "headers": {
    "Host": "httpbin.org",
    "User-Agent": "Go-http-client/2.0"
  },
  "origin": "213.230.xxx.xxx",
  "url": "https://httpbin.org/get"
}
```

Siz hech qanday server yozmadingiz — `httpbin.org` allaqachon dunyoning bir chekkasida ishlab turgan server. Siz shunchaki client bo'ldingiz, so'rov yubordingiz, u javob berdi. `origin` maydonida sizning IP manzilingiz ko'rinadi — server sizni shundan "taniydi".

E'tibor bering: `User-Agent: Go-http-client/2.0`. Server siz bilan Go dasturi orqali gaplashayotganingizni bildi. Brauzerdan kirsangiz, u yerda `Mozilla/5.0 ...` turadi. Bu — client o'zini serverga tanishtirishi.

> **🔧 Kapot ostida**
>
> `http.Get(...)` bitta qatorday ko'rinadi, lekin uning ostida bir necha bosqichli murakkab raqs bo'lib o'tadi. Go avval `httpbin.org` nomini IP manzilga aylantiradi (DNS — buni 1.3'da ko'ramiz). So'ng o'sha IP'ga TCP ulanish ochadi (2-modul mavzusi). `https` bo'lgani uchun TLS handshake qiladi va shifrlangan kanal quradi (3-modul). Faqat shundan keyin haqiqiy HTTP so'rov baytlari simdan oqib o'tadi. Bitta `http.Get` ostida to'rt modullik ish yashiringan. Kurs davomida shu qatlamlarning har birini ochamiz.

Endi teskari tomonni yozamiz — o'zimizning **serverimizni**. Bu — TezYetkaz'ning birinchi nafasi:

```go
// server.go — TezYetkaz serverining ilk versiyasi
package main

import (
	"fmt"
	"net/http"
)

func main() {
	// "/" manziliga kelgan har qanday so'rovga shu funksiya javob beradi
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "Salom! Bu TezYetkaz serveri.")
		fmt.Printf("Yangi so'rov: %s %s (kimdan: %s)\n", r.Method, r.URL.Path, r.RemoteAddr)
	})

	fmt.Println("TezYetkaz serveri :8080 portda tinglayapti...")
	http.ListenAndServe(":8080", nil) // Bu qator serverni "kutish holatiga" o'tkazadi
}
```

Bitta terminalda serverni ishga tushiring:

```bash
go run server.go
```

Boshqa terminalda client bo'ling:

```bash
curl http://localhost:8080/
```

Client terminalida:

```
Salom! Bu TezYetkaz serveri.
```

Server terminalida (bir vaqtning o'zida):

```
Yangi so'rov: GET / (kimdan: 127.0.0.1:54321)
```

Mana — siz o'z qo'lingiz bilan client-server suhbatini yaratdingiz. `curl` — client, sizning Go dasturingiz — server. `ListenAndServe` chaqirilgach, dastur "tugamaydi": u navbatdagi so'rovni kutib, abadiy tinglab turadi. Aynan shuning uchun ham u **server** — u xizmat qilish uchun mudom tayyor turadi.

> **⚠️ Amaliyotda**
>
> `defer resp.Body.Close()` — bu qatorni unutish TezYetkaz'da haqiqatan yuz bergan xato. Client kodda javob tanasi (`resp.Body`) yopilmasa, ostidagi TCP ulanish qayta ishlatish uchun pool'ga qaytmaydi va ochiqligicha qoladi. Bir necha soatlik yuqori trafikdan so'ng dasturda minglab "osilib qolgan" ulanish yig'ilib, `too many open files` xatosi bilan hammasi qulaydi. Har bir `resp` uchun `Body`'ni yopish — muhokama qilinmaydigan odat. Serverda esa har bir so'rovga status kod va javobni **albatta** qaytaring; javobsiz qoldirilgan client timeout bo'lguncha kutib, resursni band qiladi.

### 📝 O'zingizni sinang

**Test**

1. Client-server modelida aloqani odatda kim boshlaydi?
   A) Server, chunki u kuchliroq
   B) Client, so'rov yuborish orqali
   C) Ikkalasi bir vaqtda
   D) DNS server

2. Yuqoridagi `server.go`da `http.ListenAndServe(":8080", nil)` qatoridan keyingi kod qachon ishga tushadi?
   A) Darhol, keyingi qatorda
   B) Har so'rov kelganda
   C) Server to'xtaganda (odatda hech qachon)
   D) Har 8080 millisekundda

3. `User-Agent` header nima uchun kerak?
   A) Serverni tezlashtirish uchun
   B) Client o'zini serverga tanishtirishi uchun
   C) Parolni saqlash uchun
   D) IP manzilni yashirish uchun

4. `curl http://localhost:8080/` buyrug'ida `localhost` nimani anglatadi?
   A) Internetdagi umumiy server
   B) Xuddi shu kompyuterning o'zi (127.0.0.1)
   C) TezYetkaz'ning bosh serveri
   D) DNS server manzili

**Amaliy topshiriq**

1. `server.go`'ni shunday o'zgartiringki, `/salom` manziliga kelgan so'rovga "Assalomu alaykum, TezYetkaz!" deb, `/xayr` manziliga esa "Ko'rishguncha!" deb javob bersin. `curl` bilan ikkala manzilni ham sinab ko'ring.
2. Serverni ishga tushirib, uni `curl` bilan emas, **brauzeringizdan** `http://localhost:8080/` ochib sinab ko'ring. Server terminalida `RemoteAddr` va `User-Agent` qanday o'zgardi? (Maslahat: `r.UserAgent()` funksiyasidan foydalaning.)

**Mulohaza savollari**

1. Nega dunyoning aksariyat ilovalari client-server modelidan foydalanadi? Har bir telefon o'zida to'liq bazani saqlagani (peer-to-peer) qanday muammolar keltirib chiqarardi?
2. Server "abadiy tinglab turishi" kerak. Bu qanday amalga oshadi deb o'ylaysiz — dastur `while(true)` sikldami, yoki boshqacharoqmi? (2-modulda aniq javobini topasiz.)
3. Agar bitta serverga bir vaqtning o'zida million client so'rov yuborsa nima bo'ladi? Bitta ofitsiant million mijozga xizmat qila oladimi?

---

## 1.2 HTTP: internetning tili

Ikki kishi gaplashishi uchun bir tilni bilishi kerak. Client va server ham shunday — ular **HTTP** (HyperText Transfer Protocol) tilida gaplashadi. Diqqat qiling: HTTP — bu ma'lumotni bir joydan boshqasiga **eltuvchi** emas (u ishni TCP qiladi, 2-modul). HTTP — bu **so'rov va javob qanday yozilishi kerakligi haqidagi kelishuv**, ya'ni til grammatikasi.

Bozorga xat yozayotganingizni tasavvur qiling. Xatning boshida "kimga", "qaysi manzilga", "qaysi tilda" degan ma'lumot bo'ladi — bu **header**'lar. Keyin bo'sh qator. Undan keyin xatning asl mazmuni — bu **body**. HTTP so'rov ham xuddi shunday tuzilgan.

> HTTP — client va server orasida matn ko'rinishida almashuv qoidalari. Har bir so'rov: birinchi qatorda **nima qilish** kerakligi (metod + manzil), keyin **header**'lar (qo'shimcha ma'lumot), keyin bo'sh qator, keyin ixtiyoriy **body** (asosiy ma'lumot).

HTTP'ni tushunishning eng yaxshi yo'li — uni **yalang'och** ko'rish. Odatda brauzer bularni bizdan yashiradi. Keling, `curl`'ning `-v` (verbose) bayrog'i bilan pardani ochamiz:

```bash
curl -v http://localhost:8080/salom
```

Natija (`>` — bizdan serverga, `<` — serverdan bizga):

```
> GET /salom HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Fri, 15 Aug 2026 10:00:00 GMT
< Content-Length: 34
< Content-Type: text/plain; charset=utf-8
<
Assalomu alaykum, TezYetkaz!
```

Mana HTTP'ning butun jismi shu yerda. Birma-bir ochamiz.

**So'rov qatori:** `GET /salom HTTP/1.1`. Uch qismdan iborat: **metod** (`GET` — "menga ber"), **manzil** (`/salom` — nimani), **versiya** (`HTTP/1.1`).

**Metodlar** — bu client serverdan nima qilishni so'rayotganini bildiradi. Eng muhimlari:

| Metod | Ma'nosi | TezYetkaz misoli |
|-------|---------|------------------|
| `GET` | Ma'lumot ber (o'zgartirmasdan) | Restoranlar ro'yxatini olish |
| `POST` | Yangi narsa yarat | Yangi buyurtma berish |
| `PUT` | Butunlay yangila/almashtir | Profilni to'liq yangilash |
| `PATCH` | Qisman yangila | Faqat telefon raqamini o'zgartirish |
| `DELETE` | O'chir | Buyurtmani bekor qilish |

Nega bu farq muhim? Chunki `GET` **hech narsani o'zgartirmasligi** kerak — uni istagancha takrorlash mumkin. Bank hisobingizni ko'rish (`GET`) hech narsaga zarar qilmaydi. Ammo pul o'tkazish (`POST`) — buni takrorlasangiz, ikki marta pul ketadi. Bu xususiyat **idempotentlik** deyiladi va API dizaynida hayotiy ahamiyatga ega (1.4'da qaytamiz).

**Status kodlari** — serverning javobi. `200 OK` — hammasi joyida. Bularni yodlab olish shart emas, mantiqini tushunish yetarli:

| Guruh | Ma'nosi | Mashhur misollar |
|-------|---------|------------------|
| `2xx` | Muvaffaqiyat | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Boshqa joyga qara | `301 Moved`, `304 Not Modified` |
| `4xx` | **Sen** xato qilding | `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `429 Too Many Requests` |
| `5xx` | **Server** xato qildi | `500 Internal Error`, `502 Bad Gateway`, `503 Unavailable` |

Eng muhim mnemonika: **4xx — aybdor client, 5xx — aybdor server.** `404` — sen yo'q sahifani so'rading. `500` — server ichida biror narsa buzildi.

Endi TezYetkaz serverini haqiqiy HTTP'ga mos qilib yozamiz — status kod va JSON body bilan:

```go
// server.go — HTTP'ni jiddiy ishlatamiz
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
)

// Restoran ma'lumotini ifodalovchi struct
type Restoran struct {
	ID    int    `json:"id"`
	Nomi  string `json:"nomi"`
	Ochiq bool   `json:"ochiq"`
}

func main() {
	http.HandleFunc("/restoranlar", func(w http.ResponseWriter, r *http.Request) {
		// Faqat GET metodini qabul qilamiz
		if r.Method != http.MethodGet {
			w.WriteHeader(http.StatusMethodNotAllowed) // 405
			fmt.Fprintln(w, "Faqat GET so'rovi qabul qilinadi")
			return
		}

		restoranlar := []Restoran{
			{ID: 1, Nomi: "Milliy Taomlar", Ochiq: true},
			{ID: 2, Nomi: "Osh Markazi", Ochiq: false},
		}

		// Serverga: "men JSON qaytaraman" deb aytamiz
		w.Header().Set("Content-Type", "application/json; charset=utf-8")
		w.WriteHeader(http.StatusOK) // 200
		json.NewEncoder(w).Encode(restoranlar)
	})

	fmt.Println("TezYetkaz :8080 da...")
	http.ListenAndServe(":8080", nil)
}
```

Sinab ko'ramiz:

```bash
curl -v http://localhost:8080/restoranlar
```

Natija:

```
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
<
[{"id":1,"nomi":"Milliy Taomlar","ochiq":true},{"id":2,"nomi":"Osh Markazi","ochiq":false}]
```

Endi noto'g'ri metod bilan urinib ko'ring:

```bash
curl -v -X POST http://localhost:8080/restoranlar
```

```
< HTTP/1.1 405 Method Not Allowed
Faqat GET so'rovi qabul qilinadi
```

Server "yo'q, bunday qila olmaysan" deb to'g'ri javob berdi. Mana shu — HTTP'ni to'g'ri ishlatish: har xil holatga har xil status kod.

> **🔧 Kapot ostida**
>
> `Content-Length: 34` header'iga e'tibor bergandirsiz. Server javob tanasi necha bayt ekanini oldindan client'ga aytadi. Nega? Chunki TCP — bu tinimsiz oqim (stream), unda "xat tugadi" degan tabiiy chegara yo'q. Client 34 baytni o'qib bo'lgach, "javob tugadi, endi kutmayman" deb biladi. Agar `Content-Length` bo'lmasa yoki noto'g'ri bo'lsa, client kerakmas joyda kutib qotib qoladi yoki javobni yarimta o'qiydi. Katta yoki oldindan hajmi noma'lum javoblar uchun esa boshqa mexanizm bor — `Transfer-Encoding: chunked`, unda ma'lumot bo'lak-bo'lak, har birining oldida hajmi bilan yuboriladi. Go bularning barchasini avtomatik hal qiladi, lekin nima uchun kerakligini bilish — 5xx xatolarni debug qilganda asqotadi.

HTTP haqida yana bitta muhim narsa — u **stateless** (holatsiz). Bu degani, server har bir so'rovni **mustaqil**, avvalgilarini eslamasdan qabul qiladi. Ofitsiant misolida: har safar choy so'raganingizda, u sizni "birinchi marta ko'rayotgandek" muomala qiladi, avval nima buyurtqaningizni eslamaydi. Xo'sh, unda TezYetkaz'da tizimga bir marta kirib, keyin har safar qayta parol so'ramasligi qanday ishlaydi? Chunki har so'rovda client o'zini eslatuvchi bir belgi — **cookie** yoki **token** — jo'natadi. Server holatni eslamaydi, lekin client "men o'shaman" deb har safar isbot ko'rsatadi. Bu farqni tushunish 3-modulda xavfsizlikni o'rganganda juda kerak bo'ladi.

### 📝 O'zingizni sinang

**Test**

1. HTTP so'rovning birinchi qatori qanday tartibda yoziladi?
   A) Versiya, manzil, metod
   B) Metod, manzil, versiya
   C) Manzil, metod, header
   D) Header, body, metod

2. Foydalanuvchi mavjud bo'lmagan sahifani so'radi. Qaysi status kod to'g'ri?
   A) `200 OK`
   B) `500 Internal Server Error`
   C) `404 Not Found`
   D) `301 Moved Permanently`

3. Qaysi metod idempotent (bir necha marta takrorlansa ham natija bir xil qoladi) BO'LMASLIGI kerak?
   A) `GET`
   B) `POST`
   C) `PUT` (to'liq almashtirish)
   D) `DELETE`

4. "HTTP stateless" degani nima?
   A) Server hech qanday ma'lumot saqlamaydi
   B) Server har so'rovni mustaqil, avvalgilaridan xabarsiz qabul qiladi
   C) HTTP ishlatib bo'lmaydi
   D) Har so'rov shifrlanadi

5. `Content-Type: application/json` header nima uchun?
   A) Javobning hajmini bildirish
   B) Body qanday formatda ekanini client'ga aytish
   C) Serverni tezlashtirish
   D) Parolni saqlash

**Amaliy topshiriq**

1. TezYetkaz serveriga `POST /buyurtma` yo'nalishini qo'shing. U kelgan JSON body'ni (`{"restoran_id": 1, "taom": "osh"}`) o'qib olsin va `201 Created` status kodi bilan `{"buyurtma_id": 100, "holat": "qabul qilindi"}` deb javob bersin. Sinash uchun: `curl -X POST -d '{"restoran_id":1,"taom":"osh"}' http://localhost:8080/buyurtma`
2. `curl -v` bilan bir necha mashhur saytga so'rov yuboring (`curl -v https://example.com`). Ularning status kodlari va `Content-Type` header'larini yozib chiqing. Kamida bittasida `3xx` redirect topishga harakat qiling.

**Mulohaza savollari**

1. Nega `GET` so'rovi hech narsani o'zgartirmasligi kerak degan qoida bor? Agar qidiruv tizimlari (Google boti) saytingizdagi barcha `GET` havolalarini avtomatik bosib chiqsa, `GET` orqali "o'chirish" qilinadigan sayt bilan nima bo'lardi?
2. HTTP matn (text) ko'rinishida — ya'ni odam o'qiy oladigan. Bu qulaylik. Lekin qanday kamchiligi bor? (Maslahat: hajm va tezlik haqida o'ylang. 2-modulda HTTP/2 buni qanday hal qilganini ko'ramiz.)
3. Server stateless bo'lsa, savatchada turgan mahsulotlaringiz qayerda saqlanadi?

---

## 1.3 DNS: internetning manzillar kitobi

Modul boshidagi TezYetkaz falokati — aynan bu bo'limning mavzusi edi. Odam `tezyetkaz.uz` degan **nom**ni eslab qoladi. Kompyuter esa nom bilan ishlamaydi — u faqat **raqamli manzil**, ya'ni IP manzil bilan ishlaydi (masalan, `185.74.5.10`). Nomni raqamga aylantiradigan tizim — **DNS** (Domain Name System).

Eng to'g'ri o'xshatish — **telefon kitobi** (yoki mahalladagi ma'lumot idorasi). Siz "Alisher aka"ni bilasiz, lekin unga qo'ng'iroq qilish uchun raqami kerak. Telefon kitobi nomni raqamga aylantirib beradi. DNS — internet miqyosidagi, doim yangilanib turadigan, ulkan telefon kitobi.

> DNS — domen nomlarini (`tezyetkaz.uz`) IP manzillarga (`185.74.5.10`) aylantiruvchi taqsimlangan tizim. Odam nomni eslaydi, kompyuter IP bilan ishlaydi, DNS ikkisi orasidagi tarjimon.

DNS'ning eng ajablanarli tomoni — u **bitta joyda** turmaydi. Butun dunyoning telefon kitobini bitta serverga sig'dirib bo'lmaydi, va u tez-tez o'zgarib turadi. Shuning uchun DNS **iyerarxik** va **taqsimlangan**. `tezyetkaz.uz`'ni topish uchun bir necha bosqichli so'rov ketadi:

1. **Root serverlar** ("hammaning boshlig'i") — `.uz` bilan tugaydiganlarni kim biladi? deb so'raladi.
2. **TLD serverlar** (`.uz` zonasi mas'uli) — `tezyetkaz.uz`ni kim biladi? deb so'raladi.
3. **Authoritative server** (TezYetkaz'ning o'z DNS serveri) — mana, `tezyetkaz.uz = 185.74.5.10` deb aniq javob beradi.

Bularning hammasini sizning **resolver**ingiz (odatda provayder yoki `8.8.8.8` kabi ochiq DNS) siz uchun bajaradi. Buni o'z ko'zingiz bilan ko'rish uchun `dig` buyrug'i bor:

```bash
dig example.com
```

Natija (qisqartirilgan):

```
;; QUESTION SECTION:
;example.com.			IN	A

;; ANSWER SECTION:
example.com.		86400	IN	A	93.184.216.34

;; Query time: 24 msec
```

`ANSWER SECTION` — mana javob. `example.com` = `93.184.216.34`. `A` — bu **record type** (yozuv turi), "Address" degani, ya'ni IPv4 manzil. `86400` — bu **TTL** (Time To Live), sekundlarda: bu javobni 86400 soniya (bir kun) davomida eslab (cache qilib) turish mumkin, qayta so'rash shart emas.

Asosiy DNS yozuv turlari:

| Tur | Nima qiladi | Misol |
|-----|-------------|-------|
| `A` | Nomni IPv4 manziliga | `tezyetkaz.uz → 185.74.5.10` |
| `AAAA` | Nomni IPv6 manziliga | `tezyetkaz.uz → 2001:db8::1` |
| `CNAME` | Nomni boshqa nomga (taxallus) | `www.tezyetkaz.uz → tezyetkaz.uz` |
| `MX` | Pochta serveri qayerda | `tezyetkaz.uz → mail.tezyetkaz.uz` |
| `TXT` | Ixtiyoriy matn (ko'pincha tekshiruv uchun) | domen egaligini isbotlash |
| `NS` | Bu domenni qaysi DNS server biladi | `ns1.provider.uz` |

TTL — modul boshidagi falokatning kaliti. Bir tomondan u ne'mat: DNS javobi cache'lansa, har safar butun iyerarxiyani bezovta qilmaymiz, sayt tez ochiladi. Boshqa tomondan la'nat: agar IP manzilni o'zgartirsangiz, eski (noto'g'ri) yozuv butun dunyo cache'ida TTL tugaguncha yashab qoladi. TezYetkaz'da aynan shu bo'lgan — noto'g'ri yozuv katta TTL bilan tarqalib ketgan va uni "orqaga qaytarib" bo'lmagan, TTL tugashini kutishga to'g'ri kelgan.

> **⚠️ Amaliyotda**
>
> Server IP manzilini ko'chirishdan (migratsiya) **oldin** DNS yozuvining TTL'ini kichraytiring — masalan, 86400 (1 kun) o'rniga 300 (5 daqiqa) qiling va bir kun kuting. Shunda dunyodagi barcha cache eski TTL bilan yangilanadi. Endi IP'ni o'zgartirsangiz, xato bo'lsa ham atigi 5 daqiqada tuzatib qo'yasiz. Migratsiya tugagach, TTL'ni yana kattalashtiring. Bu qoidani bilmagan jamoalar "DNS'ni o'zgartirdik, lekin trafik hali ham eski serverga kelyapti, nega?!" deb tunni bedor o'tkazadi. Javob oddiy: dunyo hali ham eski javobni cache'da ushlab turibdi.

Endi DNS'ni Go kodida ishlatamiz — nomni IP'ga aylantiramiz:

```go
// dns.go — nomni IP manzillarga aylantiramiz
package main

import (
	"fmt"
	"net"
)

func main() {
	nom := "example.com"

	// Nomga bog'liq barcha IP manzillarni topamiz
	ips, err := net.LookupIP(nom)
	if err != nil {
		fmt.Println("DNS xatolik:", err)
		return
	}

	fmt.Printf("%s uchun IP manzillar:\n", nom)
	for _, ip := range ips {
		if ip.To4() != nil {
			fmt.Println("  IPv4:", ip)
		} else {
			fmt.Println("  IPv6:", ip)
		}
	}
}
```

```bash
go run dns.go
```

Kutilgan natija:

```
example.com uchun IP manzillar:
  IPv4: 93.184.216.34
  IPv6: 2606:2800:220:1:248:1893:25c8:1946
```

Bitta nom bir necha IP'ga bog'lanishi mumkin — bu **load balancing**ning eng oddiy shakli. TezYetkaz'ning bitta domeni bir necha serverga tarqatilsa, DNS har so'rovga navbatma-navbat boshqa IP qaytarib, yukni bo'lib beradi (round-robin DNS).

> **🔧 Kapot ostida**
>
> `net.LookupIP` chaqirilganda kompyuteringiz bir zumda root serverga bormaydi. Avval **eng yaqin cache**larni tekshiradi: operatsion tizimning o'z cache'i, so'ng sozlangan resolver (`/etc/resolv.conf`dagi manzil, ko'pincha router yoki provayder). Resolver ham o'z cache'iga qaraydi. Faqat hech kimda javob bo'lmasagina, resolver haqiqiy iyerarxik so'rovni (root → TLD → authoritative) boshlaydi. Shu sabab birinchi marta ochilgan sayt sekinroq, ikkinchi marta chaqmoqday tez ochiladi — ikkinchisida javob allaqachon cache'da. `dig`'ni ikki marta ketma-ket chaqirib, `Query time`ni solishtiring: ikkinchisi ancha kichik bo'ladi.

### 📝 O'zingizni sinang

**Test**

1. DNS asosan nimani nimaga aylantiradi?
   A) IP manzilni domen nomiga
   B) Domen nomini IP manzilga
   C) Parolni token'ga
   D) HTTP'ni HTTPS'ga

2. TTL nimani bildiradi?
   A) So'rov necha sekundda javob berishini
   B) DNS javobini qancha vaqt cache'da saqlash mumkinligini
   C) Serverning ishlash tezligini
   D) IP manzil versiyasini

3. `A` va `AAAA` yozuvlari orasidagi farq nima?
   A) `A` — pochta uchun, `AAAA` — veb uchun
   B) `A` — IPv4, `AAAA` — IPv6 manzil beradi
   C) `AAAA` to'rt marta tezroq
   D) Hech qanday farqi yo'q

4. Nima uchun DNS iyerarxik va taqsimlangan qilib qurilgan?
   A) Chiroyli ko'rinishi uchun
   B) Bitta serverga butun internetning manzillari sig'magani va tez-tez o'zgargani uchun
   C) Xavfsizlikni oshirish uchun
   D) Faqat `.uz` domenlari uchun

5. Bitta domen nomiga bir nechta `A` yozuvi (IP) bog'lansa nima foyda?
   A) Sayt chiroyliroq ko'rinadi
   B) Yukni bir necha serverga taqsimlash mumkin (load balancing)
   C) Parol kuchayadi
   D) TTL nolga tushadi

**Amaliy topshiriq**

1. `dig` bilan uchta o'zbek saytining (`kun.uz`, `olx.uz` va yana bittasi) IP manzillarini toping. Ularning TTL qiymatlarini solishtiring. Qaysi biri eng katta cache vaqtiga ega?
2. `dig`'ga yozuv turini bering: `dig MX gmail.com` va `dig TXT google.com`. Nimalar chiqdi? Gmail'ning pochtasi qaysi serverlarga yo'naltirilganini toping.
3. `dns.go` dasturini o'zgartiring — foydalanuvchidan domen nomini terminal argumenti sifatida oling (`os.Args`) va uning barcha IP'larini chiqaring. `go run dns.go kun.uz` shaklida ishlasin.

**Mulohaza savollari**

1. Modul boshidagi TezYetkaz falokatini eslang. Agar siz o'sha jamoada bo'lganingizda, migratsiyadan oldin qanday choralarni ko'rgan bo'lardingiz?
2. DNS so'rovlari odatda shifrlanmaydi — provayderingiz siz qaysi saytlarga kirayotganingizni ko'ra oladi. Bu qanday xavf tug'diradi? (DNS-over-HTTPS shuni hal qilishga urinadi — qidirib ko'ring.)
3. Nega birinchi marta ochilgan sayt sekinroq, keyingi safar tezroq ochiladi? Buni cache tushunchasi orqali tushuntiring.

---

## 1.4 API: arxitektura, dizayn va optimizatsiya

Endi bizda server bor, HTTP tilini bilamiz, DNS orqali topilamiz. Lekin bir necha yo'nalish yozib qo'yish bilan yaxshi **API** bo'lmaydi. API (Application Programming Interface) — bu sizning serveringiz tashqi dunyoga taqdim etadigan "menyu": qaysi manzilga, qaysi metod bilan murojaat qilsa, nima bo'lishi haqidagi kelishuv. Yomon menyu — mijozni chalg'itadi; yaxshi API — o'zini o'zi tushuntiradi.

Bugungi standart — **REST** (Representational State Transfer) uslubi. Uning yuragidagi g'oya oddiy: dunyoni **resurs**lar sifatida ko'r. TezYetkaz'da resurslar — restoranlar, buyurtmalar, kuryerlar. Har bir resursning o'z manzili (URL) bor, va HTTP metodlari ular ustidagi amallarni bildiradi.

REST dizaynining asosiy qoidalari:

**1. URL — ot, metod — fe'l.** URL manzil **narsani** bildirsin, **harakatni** emas. Harakatni HTTP metodi aytadi.

| Yomon (harakat URL'da) | Yaxshi (RESTful) |
|------------------------|------------------|
| `GET /getRestoranlar` | `GET /restoranlar` |
| `POST /createBuyurtma` | `POST /buyurtmalar` |
| `GET /deleteBuyurtma?id=5` | `DELETE /buyurtmalar/5` |

Ikkinchisi nega yaxshi? Chunki `/buyurtmalar/5` — bu doim "5-buyurtma", nima qilishing metodga bog'liq: `GET` — ko'r, `DELETE` — o'chir, `PATCH` — o'zgartir. Bitta manzil, ko'p amal — tushunarli va bashorat qilsa bo'ladigan.

**2. To'g'ri status kodlardan foydalan.** Yangi buyurtma yaratildi — `201 Created`, `200` emas. Topilmadi — `404`. Ruxsat yo'q — `403`. Client noto'g'ri ma'lumot yubordi — `400`. Bu 1.2'da o'rgangan bilimni amalda qo'llash.

**3. Versiyalash.** API vaqt o'tib o'zgaradi. Eski ilovalar ishlashdan to'xtamasligi uchun versiya qo'ying: `/v1/buyurtmalar`, keyinroq `/v2/buyurtmalar`.

Keling, TezYetkaz API'sini RESTful qilib qayta yozamiz va uning ichida **optimizatsiya**ning ikki muhim usulini ham qo'llaymiz:

```go
// api.go — RESTful TezYetkaz API (pagination va caching bilan)
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"strconv"
)

type Restoran struct {
	ID   int    `json:"id"`
	Nomi string `json:"nomi"`
}

// Katta ma'lumotlar bazasini taqlid qilamiz — 1000 ta restoran
var barchaRestoranlar []Restoran

func init() {
	for i := 1; i <= 1000; i++ {
		barchaRestoranlar = append(barchaRestoranlar, Restoran{ID: i, Nomi: fmt.Sprintf("Restoran #%d", i)})
	}
}

func restoranlarHandler(w http.ResponseWriter, r *http.Request) {
	// --- OPTIMIZATSIYA 1: Pagination ---
	// 1000 ta restoranni birato'la yubormaymiz! Sahifalab beramiz.
	limit, _ := strconv.Atoi(r.URL.Query().Get("limit"))
	if limit <= 0 || limit > 50 {
		limit = 10 // standart va maksimal chegara
	}
	offset, _ := strconv.Atoi(r.URL.Query().Get("offset"))
	if offset < 0 {
		offset = 0
	}

	oxiri := offset + limit
	if oxiri > len(barchaRestoranlar) {
		oxiri = len(barchaRestoranlar)
	}
	if offset > len(barchaRestoranlar) {
		offset = len(barchaRestoranlar)
	}
	sahifa := barchaRestoranlar[offset:oxiri]

	// --- OPTIMIZATSIYA 2: Caching ---
	// Client'ga: "bu javobni 60 sekund cache qilsang bo'ladi"
	w.Header().Set("Cache-Control", "public, max-age=60")
	w.Header().Set("Content-Type", "application/json; charset=utf-8")

	javob := map[string]any{
		"jami":       len(barchaRestoranlar),
		"limit":      limit,
		"offset":     offset,
		"natijalar":  sahifa,
	}
	json.NewEncoder(w).Encode(javob)
}

func main() {
	// v1 prefiksi — versiyalash
	http.HandleFunc("/v1/restoranlar", restoranlarHandler)
	fmt.Println("TezYetkaz API :8080 da...")
	http.ListenAndServe(":8080", nil)
}
```

Sinaymiz — birinchi sahifa:

```bash
curl "http://localhost:8080/v1/restoranlar?limit=3&offset=0"
```

```json
{"jami":1000,"limit":3,"offset":0,"natijalar":[{"id":1,"nomi":"Restoran #1"},{"id":2,"nomi":"Restoran #2"},{"id":3,"nomi":"Restoran #3"}]}
```

Keyingi sahifa:

```bash
curl "http://localhost:8080/v1/restoranlar?limit=3&offset=3"
```

```json
{"jami":1000,"limit":3,"offset":3,"natijalar":[{"id":4,"nomi":"Restoran #4"},{"id":5,"nomi":"Restoran #5"},{"id":6,"nomi":"Restoran #6"}]}
```

Ikki muhim optimizatsiya qildik. **Pagination** — 1000 ta restoranni birato'la yubormaslik. Tasavvur qiling, mijozning zaif telefoni 1000 (yoki million) yozuvni bir zumda yuklab, chizishga urinsa — ilova qotib qoladi, trafik yeb ketadi. Buning o'rniga "10 tadan" beramiz, mijoz pastga scroll qilsa keyingi 10 tani so'raydi. **Caching** — `Cache-Control: max-age=60` header'i orqali client (yoki oradagi proxy) shu javobni 60 sekund saqlab, qayta so'ramaydi. Restoranlar ro'yxati har sekundda o'zgarmaydi-ku; nega har safar serverni bezovta qilish kerak?

> **🔧 Kapot ostida**
>
> `Cache-Control` header'ini ko'rgan brauzer javobni xotirasiga yoki diskiga yozib qo'yadi. Keyingi 60 sekund ichida xuddi shu URL yana so'ralsa, brauzer **serverga umuman bormaydi** — javobni to'g'ridan-to'g'ri cache'dan oladi. Bu server yukini keskin kamaytiradi. Yana bir nozik mexanizm bor: `ETag`. Server javobga `ETag: "abc123"` (kontentning "barmoq izi") qo'shadi. Keyingi safar brauzer `If-None-Match: "abc123"` bilan so'raydi. Agar kontent o'zgarmagan bo'lsa, server butun body'ni qayta yubormaydi — atigi `304 Not Modified` deb javob beradi, va brauzer o'z cache'idagini ishlatadi. Body yo'q, faqat qisqa "o'zgarmadi" xabari — trafik keskin tejaladi. Kattaroq API'larda `ETag` — tejamkorlikning eng samarali usullaridan biri.

Yaxshi API dizayni haqida oxirgi, lekin eng muhim gap — **idempotentlik va xatolarni to'g'ri qaytarish**. Mijoz "buyurtma ber" tugmasini bosdi, tarmoq uzildi, javob kelmadi. Mijoz yana bosdi. Endi ikkita bir xil buyurtma tushdimi? Yaxshi API'da yo'q. Buning yechimi — client har `POST` bilan noyob **idempotency key** (masalan, `Idempotency-Key: uuid-1234`) yuboradi; server o'sha kalitni ko'rsa, "buni allaqachon bajardim" deb bir xil javobni qaytaradi, ikkinchi buyurtma yaratmaydi. To'lov tizimlarida bu — hayot-mamot masalasi. Bu mavzuni 4-modulda proxy va rate limiting bilan chuqurroq bog'laymiz.

> **⚠️ Amaliyotda**
>
> Eng ko'p uchraydigan API xatosi — **hamma narsani `200 OK` bilan qaytarish**, hatto xato bo'lganda ham, javob body'siga `{"error": "..."}` yozib. Bu client kodini buzadi: client `200` ni ko'rib "hammasi joyida" deb o'ylaydi, keyin body ichidagi `error`ni sezmay qoladi. HTTP status kodlari aynan shu holatlar uchun o'ylab topilgan — ulardan foydalaning. Xato — `4xx` yoki `5xx`. Ikkinchi ko'p uchraydigan xato — pagination'siz "hammasini qaytaruvchi" endpoint. Bugun bazangizda 100 ta yozuv bor, hammasi zo'r ishlaydi. Bir yildan keyin 10 million bo'ladi va o'sha endpoint butun serverni o'ldiradi. Katalog qaytaruvchi har bir endpoint kunning birinchidan pagination bilan tug'ilsin.

### 📝 O'zingizni sinang

**Test**

1. RESTful dizaynda URL nimani, HTTP metodi nimani bildirishi kerak?
   A) URL — harakatni, metod — narsani
   B) URL — narsani (ot), metod — harakatni (fe'l)
   C) Ikkalasi ham harakatni
   D) Ikkalasi ham narsani

2. Buyurtmani o'chirish uchun eng RESTful yo'l qaysi?
   A) `GET /deleteBuyurtma?id=5`
   B) `POST /buyurtma/ochirish`
   C) `DELETE /buyurtmalar/5`
   D) `GET /buyurtmalar/5/delete`

3. Yangi resurs muvaffaqiyatli yaratilganda qaysi status kod eng to'g'ri?
   A) `200 OK`
   B) `201 Created`
   C) `204 No Content`
   D) `301 Moved`

4. Pagination nima uchun kerak?
   A) Xavfsizlikni oshirish
   B) Katta ro'yxatni bir necha bo'lakka bo'lib, har safar kichik qism yuborish
   C) API'ni versiyalash
   D) Parolni tekshirish

5. `ETag` va `304 Not Modified` qanday tejamkorlik beradi?
   A) So'rovni tezroq shifrlaydi
   B) Kontent o'zgarmagan bo'lsa, server butun body'ni qayta yubormaydi
   C) DNS so'rovni tezlashtiradi
   D) Ko'proq restoran ko'rsatadi

6. Idempotency key nima muammoni hal qiladi?
   A) Sekin serverni
   B) Bir xil so'rov ikki marta yuborilganda ikki marta bajarilib ketishini
   C) Noto'g'ri parolni
   D) DNS cache'ni

**Amaliy topshiriq**

1. `api.go`'ga `GET /v1/restoranlar/{id}` yo'nalishini qo'shing — u faqat bitta restoranni ID bo'yicha qaytarsin. Topilmasa `404 Not Found` bilan `{"xato": "restoran topilmadi"}` deb javob bersin. Sinang: `curl http://localhost:8080/v1/restoranlar/5` va `curl http://localhost:8080/v1/restoranlar/99999`.
2. `curl -v` bilan `?limit=3` so'rovini yuboring va javobdagi `Cache-Control` header'ini ko'ring. Endi `limit=100` yuboring — server nima qildi? Nega maksimal chegara qo'yish muhim?
3. Bir necha real API hujjatlarini (masalan, GitHub API yoki biror ochiq API) ochib, ular pagination'ni qanday qilishini o'rganing. `limit/offset` ishlatadimi yoki `cursor`? Farqi nimada deb o'ylaysiz?

**Mulohaza savollari**

1. Nima uchun API'ni versiyalash (`/v1/`, `/v2/`) muhim? Versiyasiz API'da eski ilovalarni ishlatib turgan mijozlarga nima bo'lardi, agar siz javob formatini o'zgartirsangiz?
2. Xato holatini `200 OK` bilan qaytarish nega yomon? Bu client dasturchisiga qanday muammo tug'diradi?
3. Caching kuchli qurol, lekin xavfli ham. Restoran "ochiq/yopiq" holatini 60 sekund cache qilsangiz nima bo'ladi? Qaysi ma'lumotni cache qilish mumkin, qaysi birini yo'q — chegarani qanday belgilaysiz?

---

## Xulosa

- **Client-server modeli** internetning skeleti: client so'raydi, server javob beradi, tashabbus doim client'da. Bu model mas'uliyatni bo'lib beradi — mijoz yengil, server aqlli.
- **HTTP** — client va server gaplashadigan til. So'rov: metod + manzil + versiya, keyin header'lar, keyin body. Metodlar (`GET`/`POST`/`PUT`/`PATCH`/`DELETE`) harakatni, status kodlar (`2xx`/`3xx`/`4xx`/`5xx`) natijani bildiradi. HTTP — **stateless**: server har so'rovni mustaqil qabul qiladi.
- **DNS** — nomni IP'ga aylantiruvchi taqsimlangan telefon kitobi. Iyerarxik (root → TLD → authoritative), cache'lanadi (`TTL`), va bitta nomni bir necha IP'ga bog'lab load balancing qiladi. TTL — migratsiyada eng katta tuzoq.
- **REST API dizayni**: URL — ot, metod — fe'l; to'g'ri status kodlar; versiyalash. Optimizatsiya: **pagination** (katta ro'yxatni bo'lib berish), **caching** (`Cache-Control`, `ETag`/`304`), **idempotency** (takrorlangan so'rovdan himoya).
- Bularning barchasi — eng yuqori, Application qatlami. Bitta `http.Get` ostida DNS, TCP, TLS raqsi yashiringan. Keyingi modulda o'sha pastki qatlamlarga tushamiz.

## 🏁 Modul yakuniy sinovi

**Test**

1. Client-server modelida server o'zicha, client so'ramasdan, unga ma'lumot yubora oladimi? Odatdagi HTTP'da javob nima, va bu qoidani buzadigan texnologiya qaysi modulda o'rganiladi?
2. `PUT /buyurtmalar/5` va `PATCH /buyurtmalar/5` orasidagi farqni ayting.
3. Foydalanuvchi ruxsati bo'lmagan sahifaga kirmoqchi bo'ldi (tizimga kirmagan). `401` va `403` orasidan qaysi biri to'g'riroq, va nega?
4. `dig tezyetkaz.uz` chaqirdingiz va TTL `300` ekan. Bu nimani anglatadi va migratsiya rejalashtirayotgan bo'lsangiz nega muhim?
5. `CNAME` yozuvi nima qiladi va u qanday holatda `A` yozuvidan afzalroq?
6. RESTful API'da `GET /restoranlar/5/delete` nima uchun yomon dizayn? To'g'risini yozing.
7. `Content-Length` va `Transfer-Encoding: chunked` — ikkalasi ham nimani hal qiladi? Qaysi biri javob hajmi oldindan noma'lum bo'lganda ishlatiladi?
8. Server javobga `Cache-Control: max-age=60` qo'ydi. Client 30 sekunddan keyin xuddi shu URL'ni so'rasa, so'rov serverga yetib boradimi?
9. Idempotentlik nima, va `GET` bilan `POST`dan qaysi biri tabiiy ravishda idempotent?
10. HTTP "stateless" bo'lsa, foydalanuvchi tizimga bir marta kirib, keyin qayta-qayta parol so'ralmasligi qanday ishlaydi?

**Mini-loyiha**

TezYetkaz API'sini shu modulda o'rgangan hamma narsa bilan birlashtiring. Bitta `tezyetkaz.go` faylida quyidagilar bo'lsin:

- `GET /v1/restoranlar` — pagination bilan (`?limit=&offset=`), `Cache-Control` header'i qo'shilgan.
- `GET /v1/restoranlar/{id}` — bitta restoran; topilmasa `404` va JSON xato.
- `POST /v1/buyurtmalar` — JSON body qabul qiladi (`{"restoran_id":1, "taom":"osh"}`), tekshiradi (restoran_id bo'sh bo'lsa `400`), muvaffaqiyatda `201 Created` va yangi buyurtma ID'sini qaytaradi.
- Har bir yo'nalishda noto'g'ri metod uchun `405 Method Not Allowed`.
- Server ishlaganda har bir kelgan so'rovni terminalda `metod + yo'l + status` ko'rinishida chiqarib borsin (log).

Tayyor bo'lgach, `curl -v` bilan har bir yo'nalishni, jumladan xato holatlarini ham (noto'g'ri metod, topilmagan ID, bo'sh body) sinab chiqing. Har bir javobning status kodi mantiqan to'g'ri ekaniga ishonch hosil qiling. Keyingi modulda aynan shu serverning ostidagi `net/http`ni yechib tashlab, hammasini `net` paketi ustida o'zimiz quramiz.
