# Modul 5 — Real-Time Tizimlar: jonli aloqa

Butun kurs davomida bir qoidaga amal qildik: **aloqani doim client boshlaydi** (1-modul, client-server modeli). Client so'raydi — server javob beradi. Lekin TezYetkaz'ning eng muhim funksiyasi bu qoidani buzishni talab qiladi. Mijoz buyurtma berdi va endi kuryerni xaritada **jonli** kuzatmoqchi — kuryer harakatlanganda, xaritadagi nuqta ham harakatlansin. Server mijozga "kuryer joyi o'zgardi" deb **o'zi** xabar berishi kerak. Client so'ramasdan.

Boshida jamoa buni "polling" bilan qildi: ilova har 2 sekundda serverga "kuryer qayerda?" deb so'rardi. Ishladi, lekin dahshatli edi — minglab mijoz har 2 sekundda so'rov yuborsa, server behuda bombardimon qilinadi, aksariyat javob esa "hech narsa o'zgarmadi" bo'lardi. Kuryer joyi 30 sekund o'zgarmasa ham, ilova 15 marta bekorga so'radi. Server yonardi, batareya yeb ketardi, xarita esa baribir "sakrab" yangilanardi.

Yechim — **real-vaqtli** texnologiyalar. Bu modulda **WebSocket**ni o'rganamiz — server va client o'rtasida ikki tomonlama, doimo ochiq kanal, unda server ham o'z tashabbusi bilan xabar yubora oladi. Keyin **mikroservislar aloqasi**ni ko'ramiz — TezYetkaz o'sib, ko'p kichik servisga bo'linganda, ular o'zaro qanday gaplashadi. Va nihoyat, butun kursning yakuniy loyihasi — **0dan tunneling dasturi**: 2-modulda o'rgangan NAT to'sig'ini yengib, lokal serverni internetga chiqaruvchi dastur (ngrok'ning kichik ukasi). Bu — kursda o'rgangan hamma narsa (socket, TCP, proxy, real-vaqt) bir joyda uchrashadigan cho'qqi.

Bu, shu bilan birga, **ko'prik moduli** — u sizni networking'dan keyin o'rganadigan narsalarga (distributed systems, message queues, gRPC, cloud) ulaydi.

---

## 5.1 WebSockets & Real-time

Avval muammoni aniq qo'yaylik. Oddiy HTTP (1-modul) — bu "savol-javob": client so'raydi, server javob beradi, ulanish tugaydi. Server o'zicha "hoy, yangilik bor!" deya olmaydi. Serverdan client'ga real-vaqtli ma'lumot yetkazishning bir necha yo'li bor, ularni evolyutsiya tartibida ko'ramiz.

### Yo'l 1: Polling (eng ibtidoiy)

Client muntazam (masalan, har 2 sekundda) "yangilik bormi?" deb so'raydi. Bolaning orqa o'rindiqdan "yetib keldikmi? yetib keldikmi?" deb so'rayvergani kabi — charchatuvchi va isrofgar. Aksariyat so'rov "yo'q, hali yo'q" javobini oladi. TezYetkaz'ning dastlabki, yomon yechimi shu edi.

### Yo'l 2: Long polling (yaxshiroq, lekin hiyla)

Client so'rov yuboradi, lekin server **darhol javob bermaydi** — yangilik bo'lguncha ulanishni **ochiq ushlab turadi**, yangilik kelganda javob beradi. Client javobni olgach, darhol yangi so'rov ochadi. Bu polling'dan yaxshiroq (bekorga so'rov kam), lekin baribir har xabar uchun yangi HTTP ulanish, va bu — hiyla, tabiiy yechim emas.

### Yo'l 3: WebSocket (haqiqiy yechim)

**WebSocket** — HTTP'ning cheklovini butunlay yengadi. U bir marta ulanish o'rnatadi va uni **ikki tomonlama, doimo ochiq** kanal sifatida saqlaydi. Endi client ham, **server ham** istagan paytda xabar yubora oladi — savol kutmasdan. Telefon qo'ng'irog'i kabi: bir marta ulandingiz, keyin ikkovingiz ham istagancha gaplashasiz, har gap uchun qayta qo'ng'iroq qilmaysiz.

> WebSocket — bitta TCP ulanish ustida ikki tomonlama (full-duplex), doimo ochiq aloqa protokoli. HTTP so'rovi bilan boshlanadi (handshake), keyin "upgrade" qilinib, WebSocket protokoliga o'tadi. Undan keyin ikkala tomon ham xabar boshlashi mumkin.

Eng qiziq tafsilot: WebSocket **HTTP orqali boshlanadi**. Client oddiy HTTP so'rov yuboradi, lekin maxsus header bilan: "men bu ulanishni WebSocket'ga **yuksaltirmoqchiman** (upgrade)":

```
GET /kuryer/kuzatuv HTTP/1.1
Host: tezyetkaz.uz
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
```

Server rozi bo'lsa:

```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

`101 Switching Protocols` — esingizdami, 1-moduldagi status kodlar? `1xx` guruhini o'shanda o'tkazgan edik. Mana u yerda: `101` degani "kelishdik, endi bu ulanishda HTTP emas, WebSocket gaplashamiz". Shundan keyin o'sha **bitta TCP ulanish** WebSocket kanaliga aylanadi va ikki tomon erkin xabar almashadi.

TezYetkaz kuryer kuzatuvini WebSocket bilan yozamiz. `gorilla/websocket` kutubxonasidan foydalanamiz (Go'da eng ommabop):

```go
// ws_server.go — WebSocket bilan kuryer kuzatuvi
// go get github.com/gorilla/websocket
package main

import (
	"fmt"
	"net/http"
	"time"

	"github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
	// Real'da Origin'ni tekshiring (xavfsizlik — quyida)
	CheckOrigin: func(r *http.Request) bool { return true },
}

func kuzatuvHandler(w http.ResponseWriter, r *http.Request) {
	// HTTP ulanishni WebSocket'ga yuksaltiramiz (101 Switching Protocols)
	conn, err := upgrader.Upgrade(w, r, nil)
	if err != nil {
		return
	}
	defer conn.Close()
	fmt.Println("Yangi kuzatuvchi ulandi")

	// Server O'ZI, so'rovsiz, har sekundda kuryer joyini yuboradi!
	lat, lon := 41.3111, 69.2797 // Toshkent markazi
	for i := 0; i < 30; i++ {
		lat += 0.0005 // kuryer harakatlanyapti
		lon += 0.0003
		xabar := fmt.Sprintf(`{"lat":%.4f,"lon":%.4f,"vaqt":%d}`, lat, lon, time.Now().Unix())

		// WriteMessage — server tashabbusi bilan yuboradi
		if err := conn.WriteMessage(websocket.TextMessage, []byte(xabar)); err != nil {
			fmt.Println("Ulanish uzildi")
			return
		}
		time.Sleep(1 * time.Second)
	}
}

func main() {
	http.HandleFunc("/kuryer/kuzatuv", kuzatuvHandler)
	fmt.Println("WebSocket server :8080 da...")
	http.ListenAndServe(":8080", nil)
}
```

Buni sinash uchun oddiy HTML client (brauzerda ochasiz):

```html
<!-- kuzatuv.html -->
<!DOCTYPE html>
<html><body>
<h3>Kuryer joylashuvi (jonli)</h3>
<pre id="log"></pre>
<script>
  const ws = new WebSocket("ws://localhost:8080/kuryer/kuzatuv");
  ws.onmessage = (e) => {
    // Server O'ZI yuborgan xabar — biz so'ramadik!
    document.getElementById("log").textContent += e.data + "\n";
  };
  ws.onopen = () => console.log("Ulandik");
  ws.onclose = () => console.log("Uzildi");
</script>
</body></html>
```

Serverni ishga tushiring, `kuzatuv.html`'ni brauzerda oching. Xaritadagi kuryer joyi har sekundda **o'zi** yangilanadi — client hech narsa so'ramadi. Sahifada koordinatalar oqib kelaveradi. Mana — real-vaqt. Polling'dagi minglab bekor so'rov yo'q, faqat bitta ochiq kanal va faqat haqiqiy yangilik.

> **🔧 Kapot ostida**
>
> WebSocket handshake'dan keyin ma'lumot **HTTP formatida emas**, WebSocket "frame"lari sifatida yuboriladi. Har frame'da kichik header (2-14 bayt): bu matnmi yoki binarmi, uzunligi qancha, va (client→server bo'lsa) "masking" kaliti. Nega bunday yengil? Chunki HTTP header'lari (1-modul: `Host`, `User-Agent`, va h.k.) har xabarda takrorlanardi — real-vaqtli, tez-tez yuboriladigan kichik xabarlar uchun bu dahshatli isrof. WebSocket frame'i esa deyarli faqat foydali ma'lumotdan iborat. Yana bir nozik jihat — **masking**: client→server frame'lari tasodifiy kalit bilan XOR qilinadi. Bu shifrlash EMAS (xavfsizlik uchun emas) — bu oradagi eski proxy'lar WebSocket frame'ini xato "HTTP so'rovi" deb o'ylab, buzib qo'yishining oldini oladigan tarixiy hiyla. Va yana: WebSocket'ni ochiq tutish uchun davriy "ping/pong" frame'lari yuboriladi — agar tomon javob bermasa, ulanish o'lgan deb hisoblanadi va yopiladi (NAT jadvallari bo'sh ulanishni o'chirib yuborishini eslang, 2-modul).

WebSocket'ni 4-moduldagi proxy bilan bog'lash muhim: reverse proxy WebSocket'ni **maxsus** uzatishi kerak. Oddiy proxy so'rovni o'qib-yopadi (4.1), lekin WebSocket ulanishi ochiq qolishi kerak. Shuning uchun proxy `Upgrade` va `Connection` header'larini o'zgartirmasdan uzatishi, va ulanishni ochiq ushlab, ikki tomonlama baytlarni "quyib turishi" kerak. Nginx'da bu maxsus sozlama (`proxy_set_header Upgrade ...`). Buni bilmaslik — "WebSocket lokalda ishlaydi, lekin proxy ortida ishlamaydi" degan keng tarqalgan muammoning sababi.

> **⚠️ Amaliyotda**
>
> WebSocket'da eng ko'p e'tibordan chetda qoladigan narsa — **xavfsizlik va resurs boshqaruvi**. Birinchi: `CheckOrigin` (yuqorida `return true` qildik — bu faqat demo uchun!). Real'da boshqa sayt sizning WebSocket'ingizga ulanib, foydalanuvchi nomidan ish qilishi mumkin (CSWSH hujumi) — `Origin` header'ini albatta tekshiring. Ikkinchi: har ochiq WebSocket bitta goroutine va xotira band qiladi (2-modul: ulanish qimmat). 100 000 mijoz = 100 000 ochiq ulanish — bu jiddiy resurs. Ulanishlar sonini cheklang, bo'sh ulanishlarni ping/pong bilan tozalang, `SetReadDeadline` qo'ying. Uchinchi: WebSocket avtomatik qayta ulanmaydi — tarmoq uzilsa (mobil internet, 2-moduldagi connection migration muammosi), client o'zi qayta ulanishi kerak. Buni unutgan ilovalar "kuryer to'xtab qoldi" deb ko'rsatadi, aslida ulanish uzilgan.

### 📝 O'zingizni sinang

**Test**

1. Oddiy HTTP'ning real-vaqt uchun asosiy cheklovi nima?
   A) Sekin
   B) Server o'zi (client so'ramasdan) xabar yubora olmaydi
   C) Shifrlanmagan
   D) Faqat matn yuboradi

2. WebSocket handshake qaysi status kod bilan yakunlanadi?
   A) `200 OK`
   B) `101 Switching Protocols`
   C) `301 Moved`
   D) `426 Upgrade Required`

3. WebSocket'ning polling'dan asosiy afzalligi nima?
   A) Xavfsizroq
   B) Bitta doimiy ochiq kanal — bekor so'rovlar yo'q, server ham xabar boshlaydi
   C) HTTP ishlatmaydi
   D) Shifrlanadi

4. WebSocket handshake nima orqali boshlanadi?
   A) UDP datagram
   B) Maxsus header'li HTTP so'rovi (`Upgrade: websocket`)
   C) DNS so'rov
   D) TLS handshake

5. Ping/pong frame'lari nima uchun?
   A) Ma'lumot yuborish
   B) Ulanish tirikligini tekshirish; javob bermasa o'lik deb yopish
   C) Shifrlash
   D) Rate limiting

**Amaliy topshiriq**

1. `ws_server.go` va `kuzatuv.html`'ni ishga tushirib, brauzerda kuryer joyi jonli oqishini ko'ring. DevTools → Network → WS bo'limida WebSocket frame'larini ko'ring — har biri necha bayt? Oddiy HTTP so'rovi bilan solishtiring.
2. Serverni **ikki tomonlama** qiling: client ham xabar yuborsin (masalan, "tezroq bor!" tugmasi), server uni `ReadMessage` bilan o'qib, terminalga chiqarsin. Endi ikkovi ham xabar boshlay oladi — full-duplex.
3. Serverda ping/pong va `SetReadDeadline` qo'shing. Brauzerni yopib WebSocket'ni uzing — server "ulanish uzildi"ni qancha vaqtda sezdi? Deadline'siz-chi?

**Mulohaza savollari**

1. Polling, long polling, WebSocket — uchtasini "server client'ga qanday xabar yetkazadi" nuqtai nazaridan taqqoslang. Har biri qaysi holatda to'g'ri tanlov?
2. WebSocket bitta doimiy ulanish ochadi. 2-modulda ulanish "qimmat resurs" dedik. 1 million mijoz uchun bu qanday masshtablash muammosi tug'diradi?
3. WebSocket HTTP orqali boshlanib, keyin "upgrade" qiladi. Nega uni butunlay alohida protokol qilmasdan, HTTP ustiga qurishdi deb o'ylaysiz? (Maslahat: mavjud infratuzilma — port 443, proxy, firewall — haqida o'ylang.)

---

## 5.2 Microservices Communication

TezYetkaz o'sishda davom etdi. Boshida hammasi bitta katta dastur (monolit) edi: foydalanuvchi, buyurtma, to'lov, kuryer, bildirishnoma — bir kodda. Bu qulay boshlanish edi, lekin o'sgan sari og'irlashdi: kichik o'zgarish uchun butun tizimni qayta joylash, bir jamoa boshqasini kutish, bir qism qulasa hammasi qulashi. Yechim — **mikroservislar**: har vazifani alohida, mustaqil servisga ajratish. Endi tarmoq muammosi ilova ichiga kiradi — servislar bir-biri bilan **tarmoq orqali** gaplashadi.

```
        ┌──────────────┐
        │  API Gateway │  (4-modul: reverse proxy)
        └──────┬───────┘
     ┌─────────┼─────────┬──────────┐
     ▼         ▼         ▼          ▼
┌─────────┐┌────────┐┌────────┐┌──────────────┐
│Buyurtma ││ To'lov ││ Kuryer ││ Bildirishnoma│
│ servisi ││servisi ││servisi ││   servisi    │
└─────────┘└────────┘└────────┘└──────────────┘
```

Servislar o'zaro gaplashishining ikki asosiy uslubi bor — ularni ajratish juda muhim.

### Sinxron aloqa: so'rov-javob

Bir servis boshqasini chaqirib, **javobini kutadi**. Bu — bizga tanish client-server modeli, faqat ikkala tomon ham server (1-modul). Ikki yo'l bilan:

**REST/HTTP** — servislar bir-biriga xuddi tashqi client kabi HTTP so'rov yuboradi (1-modul API'lari). Oddiy, hamma tushunadi, debug oson.

**gRPC** — mikroservislar uchun maxsus, tezroq protokol. HTTP/2 (2-modul) ustida ishlaydi, ma'lumotni matn (JSON) emas, **binar** (Protocol Buffers) formatda yuboradi — kichikroq, tezroq parse bo'ladi. Servislar orasidagi ichki, tez-tez takrorlanadigan aloqa uchun ideal.

Sinxronning muammosi: **bog'liqlik zanjiri**. Buyurtma servisi to'lov servisini chaqirib javob kutsa, to'lov sekinlashsa — buyurtma ham sekinlashadi. Bu — 4-moduldagi kaskadli xato! Aynan shuning uchun sinxron chaqiruvlar **circuit breaker + timeout** bilan o'ralishi shart (4.3). Mikroservislar circuit breaker'ni ixtiyoriy emas, **majburiy** qiladi.

### Asinxron aloqa: xabar navbati (message queue)

Bir servis xabarni **navbatga** (queue) tashlaydi va **javob kutmaydi** — o'z ishida davom etadi. Boshqa servis navbatdan xabarni olib, o'z vaqtida bajaradi. Oradagi vositachi — **message broker** (RabbitMQ, Kafka, NATS).

Misol: buyurtma yaratildi. Buyurtma servisi "buyurtma_yaratildi" xabarini navbatga tashlaydi va darhol mijozga "qabul qilindi" deydi. Keyin — mustaqil ravishda — bildirishnoma servisi bu xabarni olib SMS yuboradi, kuryer servisi olib kuryer qidiradi, statistika servisi olib hisobga qo'shadi. Buyurtma servisi bularning hech birini kutmaydi.

> Sinxron aloqa — chaqir va javob kut (REST, gRPC); oddiy, lekin bog'liqlik va kaskadli xato xavfi. Asinxron aloqa — xabarni navbatga tashla va davom et (message queue); servislar bir-biridan ajralgan (decoupled), lekin murakkabroq.

Asinxronning ustunligi — **ajralganlik** (decoupling). Bildirishnoma servisi 5 daqiqa o'chib qolsa, buyurtmalar to'xtamaydi — xabarlar navbatda kutib turadi, servis qaytgach ularni qayta ishlaydi. Bir servisning muammosi boshqalarga tarqalmaydi. Narxi — murakkablik: broker'ni boshqarish, xabar tartibi, "kamida bir marta yetkazish" kafolatlari, va idempotentlik (1-modulni eslang: bir xabar ikki marta yetsa, ikki SMS ketmasin).

gRPC'ning "shakli"ni ko'rsatuvchi Protocol Buffers ta'rifi (kontseptual):

```protobuf
// kuryer.proto
service KuryerServisi {
  rpc KuryerTop(TopSorov) returns (KuryerJavob);
}
message TopSorov {
  double lat = 1;
  double lon = 2;
}
message KuryerJavob {
  string kuryer_id = 1;
  int32 kelish_daqiqa = 2;
}
```

Bu ta'rifdan gRPC avtomatik ravishda client va server kodini (Go, Python, va h.k.) generatsiya qiladi — servislar turli tilda yozilgan bo'lsa ham, bir xil "shartnoma" bo'yicha gaplashadi. Bu — mikroservislarning kuchi: har servis o'z tilida, lekin aniq belgilangan interfeys orqali.

> **🔧 Kapot ostida**
>
> gRPC nega REST/JSON'dan tezroq? Uch sabab, uchalasi ham kursdagi bilimga tayanadi. Birinchi: **HTTP/2** (2-modul) — bitta ulanish ustidan ko'p so'rovni parallel (multiplexing), head-of-line blocking kamroq, header'lar siqilgan (HPACK). REST odatda HTTP/1.1'da. Ikkinchi: **binar format** (Protocol Buffers) — JSON matn bo'lib, `{"lat":41.31}` kabi kalitlar har xabarda takrorlanadi va matnni parse qilish sekin; protobuf esa maydonlarni raqam (`1`, `2`) bilan belgilaydi va zich binar sifatida yuboradi — kichikroq va tezroq parse. Uchinchi: **kod generatsiya** — qo'lda JSON parse/serialize yozilmaydi, optimallashtirilgan kod avtomatik yaratiladi. Solishtiring: bir xil ma'lumot JSON'da ~50 bayt bo'lsa, protobuf'da ~10 bayt bo'lishi mumkin. Yuqori trafikli ichki aloqada bu — katta tejamkorlik. Shuning uchun tashqi API — REST (oddiy, brauzerdan ishlaydi), ichki servis aloqasi — ko'pincha gRPC.

> **⚠️ Amaliyotda**
>
> Eng katta mikroservis xatosi — **hamma narsani mikroservisga bo'lish**, kerak bo'lsa ham, bo'lmasa ham ("moda shunday"). Har servis orasidagi chaqiruv endi **tarmoq chaqiruvi** (2-modul: latency, xatolik, timeout) — funksiya chaqiruvi emas. Monolitda `tolovQil()` — nanosekund; mikroservisda u tarmoq orqali, millisekundlar, va **xato bo'lishi mumkin**. 10 ta servisni chaqiradigan bitta so'rov — 10 ta tarmoq nuqtasi, har biri sekinlashishi yoki o'lishi mumkin. Buni "distributed monolith" (taqsimlangan, lekin baribir bir-biriga qattiq bog'langan) deb atashadi — monolitning murakkabligi ustiga tarmoqning ishonchsizligini qo'shgan eng yomon holat. Qoida: mikroservisga faqat **haqiqiy sabab** bo'lganda o'ting (alohida masshtablash, alohida jamoa, alohida release tsikli). Boshlashda monolit ko'pincha to'g'ri tanlov. Va har sinxron chaqiruv — timeout, retry, circuit breaker bilan (4-modul), aks holda kaskadli xato muqarrar.

### 📝 O'zingizni sinang

**Test**

1. Sinxron va asinxron aloqaning asosiy farqi nima?
   A) Sinxron tezroq
   B) Sinxron — chaqir va javob kut; asinxron — navbatga tashla va davom et
   C) Asinxron shifrlangan
   D) Farqi yo'q

2. gRPC nega REST/JSON'dan tezroq?
   A) Ko'proq server ishlatadi
   B) HTTP/2 + binar format (protobuf) + kod generatsiya
   C) Shifrlamaydi
   D) UDP ishlatadi

3. Asinxron (message queue) aloqaning asosiy ustunligi nima?
   A) Tezlik
   B) Ajralganlik (decoupling) — bir servis o'lsa, xabarlar navbatda kutadi, boshqalar to'xtamaydi
   C) Xavfsizlik
   D) Kamroq kod

4. Nega mikroservislarda sinxron chaqiruvlar circuit breaker bilan o'ralishi SHART?
   A) Tezlik uchun
   B) Bog'liqlik zanjiri kaskadli xatoga olib keladi — bir servis o'lsa boshqalarni cho'ktiradi
   C) Shifrlash uchun
   D) Kod chiroyli bo'lishi uchun

5. "Distributed monolith" nima?
   A) Yaxshi arxitektura
   B) Servisga bo'lingan, lekin baribir qattiq bog'langan — monolit murakkabligi + tarmoq ishonchsizligi
   C) Bitta katta server
   D) Message queue

**Amaliy topshiriq**

1. Ikkita kichik HTTP servis yozing: "buyurtma servisi" (`:9001`) va "to'lov servisi" (`:9002`). Buyurtma servisi so'rov kelganda to'lov servisini HTTP bilan chaqirsin (sinxron). Endi to'lov servisini o'chiring — buyurtma servisi nima qildi? Timeout qo'ymasangiz qancha kutdi?
2. Yuqoridagi chaqiruvni 4-moduldagi circuit breaker bilan o'rang. Endi to'lov o'lganda buyurtma servisi darhol xato (yoki fallback) berdimi? Farqni his qiling.
3. Asinxronni taqlid qiling: buyurtma servisi to'lovni to'g'ridan-to'g'ri chaqirmasin, balki xabarni Go channel'iga (soddalashtirilgan "navbat") tashlasin va darhol javob bersin. Alohida goroutine ("to'lov ishchisi") channel'dan olib qayta ishlasin. Buyurtma javob berish tezligi qanday o'zgardi?

**Mulohaza savollari**

1. Monolitdan mikroservisga o'tishda funksiya chaqiruvi tarmoq chaqiruviga aylanadi. Bu qanday yangi muammolar (2 va 4-modullardan) keltirib chiqaradi?
2. TezYetkaz'da qaysi aloqa sinxron, qaysi asinxron bo'lishi kerak? "Buyurtmani tasdiqlash", "SMS yuborish", "to'lovni amalga oshirish", "statistikaga qo'shish" — har birini tasniflang va sababini ayting.
3. "Hamma narsani mikroservisga bo'lish" nega xato? Qachon monolit to'g'ri tanlov? Bu qanday umumiy muhandislik hikmatiga (1-moduldan beri takrorlanayotgan "kerak bo'lmasa qilma") bog'lanadi?

---

## 5.3 0dan Tunneling dasturini quramiz

Kursning cho'qqisiga keldik. Bu loyihada o'rgangan **hamma narsa** — socket (2-modul), TCP, NAT (2-modul), proxy (4-modul), doimiy ikki tomonlama kanal (5.1) — bitta dasturda uchrashadi. Biz **tunneling** dasturini quramiz — ngrok'ning kichik ukasi.

### Muammo: NAT devori

2.4'ni eslang. Uy kompyuteringizda TezYetkaz serverini `localhost:9001`da ishga tushirdingiz. Uni do'stingizga (yoki mijozga) ko'rsatmoqchisiz. Lekin do'stingiz `localhost:9001`ga kira olmaydi — u sizning kompyuteringizda emas. Sizning public IP'ingizga ulanmoqchi bo'lsa ham — **NAT** yo'l bermaydi: routeringiz "tashqaridan kelgan bu ulanishni ichkarida kimga bersam?" deb bilmaydi, jadvalida yozuv yo'q (2.4'dagi "Kapot ostida"ni eslang). Lokal server internetdan ko'rinmaydi. Bu — har bir dasturchi duch keladigan muammo: "lokalda ishlayapti, lekin ko'rsatolmayapman".

### Yechim: teskari yo'nalishli tunnel

NAT'ning qoidasi — **tashqaridan** kirib bo'lmaydi, lekin **ichkaridan** chiqib bo'ladi (siz istagan saytga ulanasiz-ku). Tunnel aynan shu bo'shliqdan foydalanadi. G'oya nafis:

1. Internetda ko'rinadigan **public server** bo'ladi (masalan, bulutdagi VPS — uning haqiqiy IP'si bor, NAT ortida emas).
2. Sizning uy kompyuteringizdagi **agent** o'zi (ichkaridan tashqariga — NAT ruxsat beradi!) public serverga ulanadi va bu ulanishni **ochiq ushlab turadi**.
3. Endi mijoz public serverga so'rov yuborsa, public server uni **allaqachon ochiq turgan** ulanish orqali sizning uy kompyuteringizga "orqaga" uzatadi.

NAT devorini teskari tomondan aylanib o'tdik: ulanishni **biz** ochdik (ichkaridan), lekin ustidan trafik **ikki tomonga** oqadi. Bu — 5.1'dagi "doimiy ochiq ikki tomonlama kanal" g'oyasining aynan amaliyoti va 4-moduldagi proxy'ning teskari ko'rinishi.

```
  Mijoz ──► Public server (VPS) ══════╗
           :8080 (ommaviy)            ║ agent ochgan doimiy ulanish
                                      ║ (ichkaridan tashqariga — NAT OK)
                                      ▼
                              Sizning agent'ingiz ──► localhost:9001
                              (uy kompyuteri, NAT ortida)   (TezYetkaz)
```

Buni Go'da quramiz. Ikki qism: **public server** (VPS'da ishlaydi) va **agent** (uyda ishlaydi). Soddalik uchun bitta ulanishli, o'quv versiyasi — TCP baytlarini ikki yo'nalishda quyadi.

**Public server** (internetda ko'rinadi):

```go
// tunnel_server.go — public server (VPS'da ishlaydi)
package main

import (
	"fmt"
	"io"
	"net"
)

func main() {
	// 1. Agent ulanadigan port (agent shu yerga "orqaga" ulanadi)
	agentListener, _ := net.Listen("tcp", ":7000")
	fmt.Println("Agent uchun :7000 kutilyapti...")
	agentConn, _ := agentListener.Accept()
	fmt.Println("Agent ulandi:", agentConn.RemoteAddr())

	// 2. Ommaviy port (mijozlar shu yerga keladi)
	publicListener, _ := net.Listen("tcp", ":8080")
	fmt.Println("Mijozlar uchun :8080 ochiq")

	for {
		mijozConn, err := publicListener.Accept()
		if err != nil {
			continue
		}
		fmt.Println("Mijoz keldi:", mijozConn.RemoteAddr())

		// 3. Mijoz ↔ agent baytlarini IKKI YO'NALISHDA quyamiz
		// (Bu o'quv versiyasi: bir agent ulanishini ishlatadi.
		//  Real'da har mijozga alohida stream/ulanish kerak — pastdagi izohga qarang.)
		go io.Copy(agentConn, mijozConn) // mijoz → agent
		io.Copy(mijozConn, agentConn)    // agent → mijoz
		return                            // o'quv soddaligi uchun bittadan keyin to'xtaymiz
	}
}
```

**Agent** (uy kompyuteringizda ishlaydi):

```go
// tunnel_agent.go — agent (uyda, NAT ortida ishlaydi)
package main

import (
	"fmt"
	"io"
	"net"
)

func main() {
	publicServerManzil := "PUBLIC_IP:7000" // VPS manzilingiz
	lokalServerManzil := "localhost:9001"  // uydagi TezYetkaz

	// 1. Public serverga ICHKARIDAN ulanamiz (NAT ruxsat beradi!)
	serverConn, err := net.Dial("tcp", publicServerManzil)
	if err != nil {
		fmt.Println("Public serverga ulanib bo'lmadi:", err)
		return
	}
	fmt.Println("Public serverga ulandik, tunnel ochiq")

	// 2. Lokal serverga ulanamiz
	lokalConn, err := net.Dial("tcp", lokalServerManzil)
	if err != nil {
		fmt.Println("Lokal serverga ulanib bo'lmadi:", err)
		return
	}

	// 3. Public server ↔ lokal server baytlarini IKKI YO'NALISHDA quyamiz
	go io.Copy(lokalConn, serverConn) // publicdan kelgan → lokalga
	io.Copy(serverConn, lokalConn)    // lokaldan javob → publicga
}
```

Sinash (bitta kompyuterda ham taqlid qilish mumkin, "PUBLIC_IP" o'rniga `localhost`):

```bash
# Terminal 1: uydagi TezYetkaz serveri (1-modulniki)
go run server.go   # :9001 da

# Terminal 2: public server
go run tunnel_server.go

# Terminal 3: agent
go run tunnel_agent.go

# Terminal 4: "mijoz" — public port orqali uydagi serverga kiramiz!
curl http://localhost:8080/restoranlar
```

Mijoz `:8080`ga (public server) so'rov yubordi, u tunnel orqali uydagi `:9001`ga (TezYetkaz) yetdi, javob teskari yo'l bilan qaytdi. **NAT devorini yengdik.** Mijoz uydagi serveringizga, uning IP'sini bilmasdan, NAT'ni bilmasdan kirdi. Aynan shu — ngrok, Cloudflare Tunnel, va o'nlab "expose localhost" xizmatlarining yuragi.

> **🔧 Kapot ostida**
>
> `io.Copy(dst, src)` — bu dasturning butun sehri, va u nihoyatda oddiy: `src`dan bayt o'qib `dst`ga yozadi, `src` yopilguncha. Bizga ikkita `io.Copy` kerak, chunki aloqa **ikki tomonlama** (2-modul: TCP full-duplex): biri mijoz→server, biri server→mijoz, va ikkalasi **bir vaqtda** ishlashi kerak (shuning uchun bittasi `go` bilan alohida goroutine'da). Tunnel aslida shundan iborat — ikkita baytlar oqimini ulash. HTTP'ni ham, WebSocket'ni ham, istalgan TCP protokolni ham "tushunmasdan" uzatadi, chunki u faqat **xom baytlarni** quyadi (2-modul: socket darajasi). Bu — abstraksiyaning go'zalligi: tunnel yuqoridagi protokol nima ekanini bilishi shart emas. Real ngrok esa bundan murakkabroq: bitta agent ulanishi ustidan **ko'p mijoz**ni bir vaqtda xizmat qilish uchun multiplexing kerak (5.1'dagi WebSocket frame'lari yoki HTTP/2 stream'lari kabi — har mijozga alohida "stream ID"), TLS shifrlash (3-modul), autentifikatsiya, va public domen ajratish. Bizning versiya bittadan mijozni ishlaydi — lekin yuragi aynan shu.

> **⚠️ Amaliyotda**
>
> Tunnel — kuchli, lekin **xavfli** qurol. `localhost`ingizni internetga chiqarganingizda, siz uni **butun dunyoga** ochasiz — 3-moduldagi barcha hujumlar (SQL injection, DoS, skanerlovchi botlar) endi sizning lokal serveringizga yo'naltirilishi mumkin. Development serveri odatda himoyasiz (debug rejimi yoqilgan, xatolar to'liq ko'rsatiladi, autentifikatsiya yo'q) — uni ochiq internetga chiqarish o'ta xavfli. Qoida: tunnel'ni faqat vaqtincha, aniq maqsad uchun (demo, webhook sinovi) ishlating, autentifikatsiya qo'ying, ishlatib bo'lgach **darhol yoping**. Ikkinchi xato: production'da tunnel ishlatish. Tunnel — development va sinov asbobi; ishlab chiqarishda to'g'ri infratuzilma (4-moduldagi reverse proxy, cloud load balancer, to'g'ri DNS) kerak. Uchinchi: bizning o'quv kodimizda xatoliklar tekshirilmagan va bitta mijoz bilan cheklangan — bu ataylab, tushunarli bo'lishi uchun. Uni "as-is" ishlatmang; real ehtiyoj bo'lsa, ngrok/Cloudflare Tunnel kabi pishgan asbobni oling.

### 📝 O'zingizni sinang

**Test**

1. Nega uy kompyuteringizdagi serverga do'stingiz tashqaridan to'g'ridan-to'g'ri kira olmaydi?
   A) Server yomon
   B) NAT tashqaridan kelgan ulanish uchun jadvalida yozuv topmaydi (2-modul)
   C) DNS ishlamaydi
   D) TLS yo'q

2. Tunnel NAT'ni qanday aylanib o'tadi?
   A) NAT'ni buzadi
   B) Agent ichkaridan tashqariga ulanadi (NAT ruxsat beradi) va ulanishni ochiq ushlab, trafikni ikki tomonga oqizadi
   C) IPv6 ishlatadi
   D) Portni ochadi

3. Tunnel dasturining "yuragi" nima?
   A) DNS
   B) Ikki yo'nalishda xom baytlarni quyish (ikkita `io.Copy`)
   C) Shifrlash
   D) Rate limiting

4. Nega tunnel yuqoridagi protokolni (HTTP, WebSocket) "tushunishi" shart emas?
   A) U faqat xom baytlarni uzatadi (socket darajasi) — protokoldan mustaqil
   B) Barcha protokol bir xil
   C) U faqat HTTP'ni biladi
   D) Protokolni DNS aniqlaydi

5. Tunnel ishlatishda eng katta xavf nima?
   A) Sekinlik
   B) Himoyasiz lokal serverni butun internetga (barcha hujumlarga) ochib qo'yish
   C) Ko'p xotira
   D) DNS buzilishi

**Amaliy topshiriq**

1. To'liq tizimni bitta kompyuterda (`localhost` bilan) ishga tushiring: 1-moduldagi TezYetkaz serveri + tunnel server + agent. `curl` bilan public port orqali uydagi serverga kiring. Ishladimi? Har terminaldagi loglarni kuzatib, so'rov qaysi yo'ldan o'tganini kuzating.
2. Tunnel orqali oddiy HTTP emas, **WebSocket** (5.1'dagi `ws_server.go`) o'tkazishga urinib ko'ring. Ishladimi? Nega tunnel WebSocket'ni ham "tushunmasdan" uzata oldi? (Maslahat: xom baytlar.)
3. O'quv kodning cheklovini his qiling: **ikkita** mijoz bir vaqtda ulanishga urinsin. Nima bo'ldi? Nega bitta agent ulanishi bir vaqtda ko'p mijozni ishlay olmaydi? Buni hal qilish uchun nima kerak (multiplexing g'oyasi)?

**Mulohaza savollari**

1. Tunnel bu kursning qaysi mavzularini birlashtiradi? Socket, NAT, TCP full-duplex, proxy, doimiy kanal — har birining tunneldagi rolini ayting.
2. Bizning tunnel bittadan mijozni ishlaydi. Real ngrok ko'p mijozni bitta agent ulanishi ustidan xizmat qiladi — buning uchun multiplexing (har mijozga stream ID) kerak. Bu 5.1'dagi WebSocket frame'lari yoki gRPC'ning HTTP/2 stream'lariga qanday o'xshaydi?
3. Tunnel "ichkaridan chiqib bo'ladi, tashqaridan kirib bo'lmaydi" NAT qoidasidan foydalanadi. Bu bir "cheklov"ni "yechim"ga aylantirishning ajoyib misoli. Kursda yana qaysi joyda cheklov (yoki muammo) yechimga aylandi? (Maslahat: UDP "ishonchsizligi" → QUIC, HTTP "stateless"ligi → masshtablash.)

---

## Xulosa

- **WebSocket** — HTTP'ning "server o'zi xabar bera olmaydi" cheklovini yengadi. HTTP handshake bilan boshlanib (`101 Switching Protocols`), bitta TCP ulanishni ikki tomonlama, doimo ochiq kanalga aylantiradi. Polling → long polling → WebSocket evolyutsiyasi. Yengil frame'lar, masking, ping/pong. Proxy ortida maxsus sozlama, xavfsizlikda `Origin` tekshiruvi va resurs boshqaruvi shart.
- **Mikroservislar** — vazifalarni mustaqil servislarga bo'lish; endi ular tarmoq orqali gaplashadi. **Sinxron** (REST — oddiy; gRPC — HTTP/2+binar, tez, ichki aloqa uchun): bog'liqlik va kaskadli xato xavfi, shuning uchun circuit breaker majburiy. **Asinxron** (message queue): ajralganlik, chidamlilik, lekin murakkabroq. "Hamma narsani mikroservisga bo'lish" — xato; kerak bo'lganda o'ting.
- **Tunneling** — kursning cho'qqisi. NAT'ning "ichkaridan chiqib bo'ladi" bo'shlig'idan foydalanib, lokal serverni internetga chiqaradi. Yuragi — ikki yo'nalishda xom baytlarni quyish (`io.Copy` × 2). Protokoldan mustaqil (socket darajasi). Kuchli, lekin xavfli — faqat vaqtincha, himoyalangan holda ishlatilsin.
- Butun kurs shu modulda tugadi: socket, TCP/UDP, NAT, HTTP, TLS, proxy, real-vaqt — hammasi tunnelda va mikroservislarda birga ishlaydi. Cheklovlar (NAT, HTTP stateless, UDP ishonchsizligi) ko'pincha yechimlarga aylandi.

## 🏁 Modul yakuniy sinovi

**Test**

1. Oddiy HTTP nega real-vaqtli kuryer kuzatuvi uchun yaramaydi? WebSocket buni qanday hal qiladi?
2. Polling, long polling, WebSocket — uchtasini taqqoslang. Har biri qaysi holatda to'g'ri?
3. WebSocket handshake qanday boshlanadi va qaysi status kod bilan yakunlanadi? Nega HTTP ustiga qurilgan?
4. WebSocket frame'i nega HTTP so'rovidan yengilroq? Masking va ping/pong nima uchun?
5. Reverse proxy WebSocket'ni nega maxsus uzatishi kerak? Buni bilmaslik qanday muammoga olib keladi?
6. Sinxron va asinxron servis aloqasini taqqoslang. Har birining ustunligi va narxi nima?
7. gRPC nega REST/JSON'dan tezroq? Uchala sababni (kursdagi bilimga tayanib) ayting.
8. Nega mikroservislarda sinxron chaqiruvlar circuit breaker + timeout bilan o'ralishi shart? Bu 4-modul bilan qanday bog'lanadi?
9. "Distributed monolith" nima va nega u eng yomon holat? "Hamma narsani mikroservisga bo'lish" nega xato?
10. NAT nega uy serveringizni internetdan yashiradi? Bu 2-moduldagi qaysi mexanizmga bog'liq?
11. Tunnel NAT'ni qanday "aylanib o'tadi"? Nega ulanishni agent (ichkaridan) ochishi hal qiluvchi ahamiyatga ega?
12. Tunnel dasturi nega yuqoridagi protokolni (HTTP/WebSocket) tushunmasdan uzata oladi? Bu qanday abstraksiya?

**Yakuniy loyiha (butun kursning cho'qqisi)**

TezYetkaz'ning to'liq real-vaqtli, taqsimlangan tarmoq qatlamini quring. Bu — 5 modul bilimini bir joyga jamlaydigan katta loyiha:

1. **Real-vaqtli kuryer kuzatuvi (WebSocket):**
   - Kuryerlar UDP orqali (2-modul) joylashuvni "kuryer servisi"ga yuboradi.
   - Mijozlar WebSocket (5.1) orqali ulanib, o'z buyurtmasidagi kuryerning joyini **jonli** oladi.
   - `Origin` tekshiruvi, ping/pong, `SetReadDeadline`, va uzilganda qayta ulanish (client tomonda).

2. **Mikroservis arxitekturasi:**
   - Kamida uchta servis: buyurtma (`:9001`), to'lov (`:9002`), kuryer (`:9003`).
   - Buyurtma → to'lov: **sinxron** (HTTP/gRPC), circuit breaker + timeout bilan (4-modul).
   - Buyurtma → bildirishnoma: **asinxron** (Go channel'li soddalashtirilgan navbat).
   - To'lov servisini o'ldirib, circuit breaker ishlashini, buyurtma tizimi qulamasligini ko'rsating.

3. **Infratuzilma (4-modul):**
   - Hammasining oldiga o'z reverse proxy'ngiz: load balancing, rate limiting, X-Forwarded-For. WebSocket'ni to'g'ri uzatsin.

4. **Xavfsizlik (3-modul):**
   - Barcha tashqi trafik HTTPS/WSS (TLS). Prepared statement, input escaping, timeout.

5. **Tunnel (5.3):**
   - Butun tizimni o'z tunnelingiz orqali "internetga" (localhost taqlidida) chiqaring va tashqaridan sinang.

Har bir qismni sinang va nima uchun aynan shu tanlov qilinganini (TCP yoki UDP? sinxron yoki asinxron? WebSocket yoki polling?) qisqa hujjatda asoslang. Bu hujjat — sizning networking'ni haqiqatan o'zlashtirganingizning isboti. `tezyetkaz.uz` yozib Enter bosganda nima bo'lishini endi paket darajasida, socket darajasida, TLS handshake darajasida bilasiz.

---

## Keyingi qadam: bu ko'prik qayerga olib boradi

Tabriklaymiz — siz networking'ni Application qatlamidan xom socketgacha, NAT'dan QUIC'gacha, hujumdan himoyagacha o'zlashtirdingiz. Bu bilim quyidagilarga eshik ochadi:

- **Distributed Systems** — mikroservislar (5.2) sizni consensus (Raft), taqsimlangan tranzaksiyalar, CAP teoremasi, event sourcing dunyosiga olib boradi.
- **Cloud & DevOps** — reverse proxy (4-modul), load balancing, TLS — bular Kubernetes, service mesh (Istio/Envoy), API gateway'larning poydevori. Endi ular sizga sehr emas.
- **gRPC va Protocol Buffers** (5.2) — zamonaviy servis-servis aloqasining standarti; chuqurroq o'rganishga arziydi.
- **Xavfsizlik (Security)** — 3-modul faqat boshlanishi; OWASP Top 10, penetration testing, zero-trust arxitektura kutmoqda.
- **Performance Engineering** — 3.4'dagi profillash, caching, N+1 — kattaroq masshtabda: CDN, database sharding, kesh strategiyalari.

Har qaysisi alohida kurs. Lekin ularning hammasi ostida — **tarmoq**. Siz endi uning tilini bilasiz.
