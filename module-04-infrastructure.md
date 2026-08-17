# Modul 4 — Networking in Infrastructure: kattalashuv

TezYetkaz o'sdi. Bir server yetmay qoldi — endi o'nta server buyurtmalarni ko'tarardi. Lekin yangi muammolar paydo bo'ldi. Mijoz `tezyetkaz.uz`ga kirsa, qaysi serverga borishi kerak? Bir server o'lsa, mijoz "server topilmadi" ko'rmasligi kerak. Bitta yovuz bot soniyasiga 10 000 so'rov yuborsa, u butun tizimni bo'g'masligi kerak. To'lov servisi sekinlashsa, u butun ilovani o'zi bilan cho'ktirmasligi kerak. Bir kuni aynan shu oxirgisi bo'ldi: to'lov provayderi sekinlashdi, TezYetkaz'ning har bir so'rovi to'lovni kutib osilib qoldi, ulanishlar tugadi, va **butun ilova** — hatto to'lovga aloqasi yo'q "restoran ko'rish" ham — qulab tushdi. Bitta zaif bo'g'in butun zanjirni uzdi.

Bu muammolarning yechimi — kod ichida emas, **infratuzilma** darajasida. Yechim serverning **oldiga** qo'yiladigan aqlli qatlam — **proxy**. Bu modulda proxy nima ekanini, uning ustida qanday himoya mexanizmlari qurilishini o'rganamiz: **rate limiting** (yovuz botni jilovlash), **circuit breaker** (zaif bo'g'in butun tizimni cho'ktirmasligi). Oxirida esa — modulning cho'qqisi — TezYetkaz serverlari oldiga **o'z reverse proxy'mizni 0dan quramiz**, ichiga load balancing, rate limiting va circuit breaker'ni joylaymiz.

---

## 4.1 "Proxy" konsepsiyasi

Proxy — bu "vositachi". Ikki tomon o'rtasida turib, so'rovlarni uzatadigan oraliq server. Oddiy ko'rinsa-da, bu tushuncha butun zamonaviy infratuzilmaning tayanchi. Ikki xil proxy bor, va ularni chalkashtirmaslik juda muhim — farqi **kim kimni himoya qiladi**da.

### Forward proxy: clientning vakili

Vazifada ishonchli vakilingiz bor deylik — hujjatlarni siz emas, u topshiradi. Muassasa uchun so'rov "vakildan" keldi, sizdan emas. **Forward proxy** — client tomonda turadi, clientlar nomidan so'rov yuboradi. Server kim so'raganini bilmaydi — u faqat proxy'ni ko'radi.

Qayerda ishlatiladi: kompaniya xodimlari internetga bitta proxy orqali chiqadi (kim qaysi saytga kirganini nazorat qilish, ba'zi saytlarni bloklash uchun); VPN (aslida forward proxy'ning bir turi); geografik cheklovni chetlab o'tish. Muhimi: **forward proxy clientni yashiradi/himoya qiladi**.

### Reverse proxy: serverning vakili

Endi teskarisi. Kattakon kompaniyaning qabulxonasini tasavvur qiling — tashqaridan kelgan hamma birinchi qabulxonaga (reception) keladi, keyin u sizni kerakli bo'limga yo'naltiradi. Siz kompaniya ichida qaysi xona, qaysi xodim borligini bilmaysiz — faqat qabulxonani ko'rasiz. **Reverse proxy** — server tomonda turadi, tashqaridan kelgan so'rovlarni orqadagi haqiqiy serverlarga taqsimlaydi. Client orqada nechta server borligini, qaysi biriga borganini bilmaydi — u faqat proxy'ni ko'radi.

> Forward proxy — **client** tomonida, clientni yashiradi (server kimligini bilmaydi). Reverse proxy — **server** tomonida, serverlarni yashiradi (client nechta server borligini bilmaydi).

TezYetkaz'ga aynan **reverse proxy** kerak. U nima beradi:

1. **Load balancing** — so'rovlarni o'nta server o'rtasida taqsimlash, hech birini bo'g'maslik.
2. **TLS termination** — shifrlashni (3-modul) bir joyda, proxy'da hal qilish; orqadagi serverlar oddiy HTTP bilan ishlayveradi (ichki tarmoq xavfsiz).
3. **Yagona kirish nuqtasi** — barcha xavfsizlik, rate limiting, logging bir joyda.
4. **Serverlarni yashirish** — hujumchi haqiqiy serverlarning IP'sini ko'rmaydi.
5. **Caching va compression** — proxy darajasida (3-modul texnikalari, markazlashgan).

Amaliyotda reverse proxy sifatida **Nginx**, **HAProxy**, **Envoy**, yoki **Traefik** ishlatiladi. Load balancing eng oddiy shakli — **round-robin**: so'rovlar navbatma-navbat har serverga (1, 2, 3, 1, 2, 3...). Boshqa usullar: **least connections** (eng kam band serverga), **IP hash** (bir mijoz doim bir serverga — sessiya uchun).

Go'da reverse proxy standart kutubxonada bor — bu qanchalik fundamental ekanini ko'rsatadi:

```go
// oddiy_proxy.go — standart kutubxona reverse proxy
package main

import (
	"net/http"
	"net/http/httputil"
	"net/url"
)

func main() {
	// Orqadagi haqiqiy server
	orqa, _ := url.Parse("http://localhost:9001")
	proxy := httputil.NewSingleHostReverseProxy(orqa)

	// Proxy :8080 da tinglaydi, hammani :9001 ga uzatadi
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		// Client kim ekanini orqa serverga aytamiz
		r.Header.Set("X-Forwarded-For", r.RemoteAddr)
		proxy.ServeHTTP(w, r)
	})

	http.ListenAndServe(":8080", nil)
}
```

Orqada 1-moduldagi TezYetkaz serveringizni `:9001`da ishga tushiring, keyin bu proxy'ni `:8080`da. Endi:

```bash
curl http://localhost:8080/restoranlar
```

So'rov proxy'ga (`:8080`) keldi, u uni orqa serverga (`:9001`) uzatdi, javobni qaytardi. Client `:9001`ni umuman ko'rmadi — u faqat proxy bilan gaplashdi. Mana reverse proxy'ning yuragi.

> **🔧 Kapot ostida**
>
> Reverse proxy so'rovni oddiygina "uzatib qo'ymaydi" — u aslida **ikkita alohida ulanish** yuritadi. Birinchisi: client ↔ proxy (bu yerda TLS terminatsiya bo'ladi, ya'ni proxy shifrni ochadi). Ikkinchisi: proxy ↔ orqa server (ko'pincha oddiy HTTP, ichki tarmoqda). Proxy client so'rovini o'qib, uni qayta yasab, orqa serverga yangi so'rov sifatida yuboradi, javobni oladi, va uni client'ga qaytaradi. Shu sabab proxy `X-Forwarded-For` header'ini qo'shishi kerak — aks holda orqa server har so'rov proxy'dan kelganini ko'radi va **haqiqiy client IP'sini bilmaydi** (3-moduldagi rate limiting, logging buzriladi). Bu keng tarqalgan xato: "loglarimda hamma so'rov bitta IP'dan (proxy'dan) kelyapti" — chunki `X-Forwarded-For` sozlanmagan. Yana bir nozik jihat: proxy ↔ orqa server ulanishlari **pool**da qayta ishlatiladi (3.4) — har client so'roviga yangi orqa ulanish ochilmaydi.

> **⚠️ Amaliyotda**
>
> `X-Forwarded-For` header'iga **ko'r-ko'rona ishonmaslik** kerak — bu ikki tomonlama xato manbai. Bir tomondan, uni sozlamasangiz — orqa server client IP'sini yo'qotadi. Boshqa tomondan, unga to'liq ishonsangiz — hujumchi bu header'ni **o'zi soxta** qo'yib yuborishi mumkin ("men `X-Forwarded-For: 1.2.3.4` deb yozaman, rate limit meni boshqa IP deb o'ylaydi"). To'g'ri yondashuv: faqat **o'zingizning ishonchli proxy'ingiz** qo'ygan `X-Forwarded-For`ga ishoning, tashqaridan to'g'ridan-to'g'ri kelgan bu header'ni tashlab yuboring. Nginx/proxy sozlamasida "ishonchli proxy ro'yxati" (trusted proxies) shu uchun bor.

### 📝 O'zingizni sinang

**Test**

1. Forward va reverse proxy orasidagi asosiy farq nima?
   A) Forward tezroq
   B) Forward — client tomonida (clientni yashiradi), reverse — server tomonida (serverlarni yashiradi)
   C) Reverse shifrlaydi, forward yo'q
   D) Farqi yo'q

2. TezYetkaz'ga o'nta server oldiga qaysi turdagi proxy kerak?
   A) Forward proxy
   B) Reverse proxy
   C) VPN
   D) DNS proxy

3. Round-robin load balancing qanday ishlaydi?
   A) Eng bo'sh serverga
   B) So'rovlarni navbatma-navbat har serverga (1,2,3,1,2,3...)
   C) Tasodifiy
   D) Doim bitta serverga

4. `X-Forwarded-For` header nega kerak?
   A) Shifrlash uchun
   B) Orqa server haqiqiy client IP'sini bilishi uchun
   C) Tezlik uchun
   D) DNS uchun

5. TLS termination reverse proxy'da nima qiladi?
   A) Serverni o'chiradi
   B) Shifrni proxy'da ochadi; orqadagi serverlar oddiy HTTP bilan ishlaydi
   C) Sertifikatni o'chiradi
   D) Rate limit qo'yadi

**Amaliy topshiriq**

1. 1-moduldagi TezYetkaz serverini `:9001`da, `oddiy_proxy.go`'ni `:8080`da ishga tushiring. `curl http://localhost:8080/restoranlar` bilan sinang. Orqa server terminalida so'rov ko'rindimi? `RemoteAddr` nima — client IP'simi yoki proxy IP'simi?
2. **Ikkita** orqa server ishga tushiring (`:9001` va `:9002`, har biri o'zini terminalga chiqarsin). Proxy'ni round-robin qiladigan qilib o'zgartiring (so'rovlarni navbatma-navbat ikkisiga yuborsin). 6 marta `curl` qiling — so'rovlar teng taqsimlandimi?
3. Proxy'da `X-Forwarded-For`ni to'g'ri qo'ying va orqa serverda uni o'qib chiqaring (`r.Header.Get("X-Forwarded-For")`). Endi orqa server haqiqiy client IP'sini ko'ryaptimi?

**Mulohaza savollari**

1. Modul boshidagi TezYetkaz muammolari (qaysi serverga borish, server o'lsa nima bo'ladi, hujumchi IP'ni ko'rmasligi) — reverse proxy ularning har birini qanday hal qiladi?
2. Nega TLS terminatsiyani proxy'da qilish qulay? Orqadagi 10 ta serverning har biriga sertifikat qo'yishdan nimasi yaxshi?
3. `X-Forwarded-For`ga ko'r-ko'rona ishonish qanday hujumga yo'l ochadi? "Ishonchli proxy" tushunchasi buni qanday hal qiladi?

---

## 4.2 Rate Limiting & Throttling

Modul boshidagi "yovuz bot soniyasiga 10 000 so'rov" muammosi shu bo'limники. **Rate limiting** — bir manbadan (IP, foydalanuvchi, API kalit) kelayotgan so'rovlar sonini vaqt birligida cheklash. U tizimni himoya qiladi: bitta ochko'z client (yoki DoS boti) barcha resurslarni yeb, boshqalarga joy qoldirmasligini oldini oladi.

Choyxona misolini eslang: bitta mijoz kelib 100 ta choynak so'rasa, ofitsiant "birato'la ko'pi bilan 3 ta, keyingisini oldingisi tugagach" deydi — shunda boshqa mijozlar ham xizmat oladi. Rate limiting — internetning shu qoidasi.

### Algoritmlar

Rate limiting'ni amalga oshirishning bir necha yo'li bor. Ikkitasini chuqur ko'ramiz.

**Token Bucket (token chelagi)** — eng keng tarqalgan. Har clientga bitta "chelak" bor, unda tokenlar turadi. Har so'rov bitta token yeydi. Chelak bo'sh bo'lsa — so'rov rad etiladi (`429 Too Many Requests`). Chelakka tokenlar **doimiy tezlikda** to'ldiriladi (masalan, soniyada 10 ta). Chelakning sig'imi bor (masalan, 20). Bu — moslashuvchan: client bir zumda 20 ta so'rov "portlata" oladi (burst), keyin soniyada 10 tadan davom etadi.

**Fixed/Sliding Window (oyna)** — vaqtni oynalarga bo'lish. "Har daqiqada maksimal 100 so'rov". Oddiy, lekin oyna chegarasida muammo: 59-soniyada 100 va 61-soniyada yana 100 = 2 soniyada 200 so'rov. Sliding window buni silliqlashtiradi.

Token bucket'ni Go'da yozamiz — Go'ning `golang.org/x/time/rate` paketi aynan shu:

```go
// rate_limit.go — IP bo'yicha token bucket rate limiter
package main

import (
	"net/http"
	"sync"

	"golang.org/x/time/rate"
)

// Har IP uchun alohida limiter
var (
	limiterlar = make(map[string]*rate.Limiter)
	mu         sync.Mutex
)

func getLimiter(ip string) *rate.Limiter {
	mu.Lock()
	defer mu.Unlock()
	lim, bor := limiterlar[ip]
	if !bor {
		// soniyada 5 token, chelak sig'imi 10 (burst)
		lim = rate.NewLimiter(5, 10)
		limiterlar[ip] = lim
	}
	return lim
}

func rateLimitMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		ip := r.RemoteAddr // real'da X-Forwarded-For (ishonchli bo'lsa)
		if !getLimiter(ip).Allow() {
			w.Header().Set("Retry-After", "1")
			http.Error(w, "Juda ko'p so'rov. Biroz kuting.", http.StatusTooManyRequests) // 429
			return
		}
		next.ServeHTTP(w, r)
	})
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("OK\n"))
	})
	http.ListenAndServe(":8080", rateLimitMiddleware(mux))
}
```

Ishga tushiring va tez-tez so'rov yuboring:

```bash
# 20 ta so'rovni ketma-ket yuboramiz
for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code} " http://localhost:8080/; done; echo
```

Natija (taxminan):

```
200 200 200 200 200 200 200 200 200 200 429 429 429 429 429 429 429 429 429 429
```

Birinchi ~10 ta (chelak sig'imi) `200` bo'ldi, keyin chelak bo'shab, qolganlari `429 Too Many Requests`. Bir soniya kutib qayta yuborsangiz, chelak to'ldirilib, yana o'tadi. Mana — yovuz bot jilovlandi, lekin normal foydalanuvchi bemalol ishlaydi.

**Throttling** — rate limiting'ning yumshoqroq ukasi. Rate limiting so'rovni **rad etadi** (`429`), throttling esa uni **sekinlashtiradi** (navbatga qo'yadi, kechiktiradi). Masalan, ortiqcha so'rovni darhol rad etmasdan, "500ms kutib turgin, keyin bajaraman" deydi. Qaysi biri kerakligi vazifaga bog'liq: API uchun odatda rad etish (`429`) toza, lekin ba'zi holatlarda silliq sekinlashtirish yaxshiroq.

> **🔧 Kapot ostida**
>
> Token bucket nega shunchalik ommabop? Chunki u ikki narsani bir vaqtda beradi: **o'rtacha tezlik cheklovi** (to'ldirish tezligi) va **portlash imkoni** (burst — chelak sig'imi). Real trafik "tekis" emas — foydalanuvchi sahifani ochganda bir zumda 15 ta so'rov (rasm, CSS, JS) yuboradi, keyin jimib qoladi. Qat'iy "soniyada 5 ta" cheklovi bu normal portlashni ham rad etardi. Token bucket esa jamg'arilgan tokenlar hisobiga portlashga ruxsat beradi, lekin **o'rtacha** tezlikni ushlab turadi. Ichida atigi ikki son saqlanadi: qolgan tokenlar soni va oxirgi to'ldirish vaqti. So'rov kelganda: "o'tgan vaqt × to'ldirish tezligi" qadar token qo'shiladi (sig'imdan oshmasa), keyin bittasi yeyiladi. Shuning uchun u **juda arzon** — millionlab clientga scale bo'ladi. Katta tizimda bu holat Redis'da markazlashgan saqlanadi (barcha proxy nusxalari bir xil hisobni ko'rishi uchun).

> **⚠️ Amaliyotda**
>
> Rate limiting'ni **noto'g'ri kalit** bo'yicha qilish keng tarqalgan xato. Agar `RemoteAddr` (proxy IP'si) bo'yicha limit qo'ysangiz — 4.1'da aytganday, hamma so'rov proxy'dan ko'rinadi va **barcha foydalanuvchi bitta chelakni bo'lishadi**: bitta bot hammani `429`ga tiqib qo'yadi. To'g'ri kalit — ishonchli `X-Forwarded-For` (haqiqiy client IP) yoki, autentifikatsiyalangan bo'lsa, foydalanuvchi/API kalit ID'si. Ikkinchi tez-tez uchraydigan xato — `429` javobiga **`Retry-After` header'ini qo'ymaslik**: yaxshi client bu header'ni ko'rib "qancha kutay" bilishi kerak, aks holda u darhol qayta uradi va ahvolni battar qiladi. Uchinchisi — limiter map'ini **hech qachon tozalamaslik**: har yangi IP uchun yozuv qo'shiladi, million IP'dan keyin xotira tugaydi (memory leak). Eski, faol bo'lmagan limiterlarni davriy tozalash kerak.

### 📝 O'zingizni sinang

**Test**

1. Rate limiting nimani cheklaydi?
   A) Javob hajmini
   B) Bir manbadan vaqt birligida kelayotgan so'rovlar sonini
   C) Serverlar sonini
   D) TLS versiyasini

2. Rate limit oshganda qaysi status kod qaytariladi?
   A) `404`
   B) `429 Too Many Requests`
   C) `500`
   D) `403`

3. Token bucket'ning "burst" (portlash) imkoni nima?
   A) Serverni tezlashtirish
   B) Jamg'arilgan tokenlar hisobiga bir zumda ko'proq so'rovga ruxsat, lekin o'rtacha tezlik saqlanadi
   C) Xato
   D) Shifrlash

4. Rate limiting va throttling farqi nima?
   A) Bir xil narsa
   B) Rate limiting so'rovni rad etadi (`429`), throttling sekinlashtiradi (navbatga qo'yadi)
   C) Throttling tezroq
   D) Rate limiting faqat HTTPS'da

5. Nega proxy IP (`RemoteAddr`) bo'yicha rate limit qo'yish xato?
   A) Sekin
   B) Hamma so'rov proxy'dan ko'rinadi — barcha foydalanuvchi bitta chelakni bo'lishadi
   C) Ko'p xotira
   D) `429` chiqmaydi

**Amaliy topshiriq**

1. `rate_limit.go`'ni ishga tushirib, yuqoridagi `for` sikl bilan 20 ta tez so'rov yuboring. Nechta `200`, nechta `429` chiqdi? Endi 2 soniya kutib qayta yuboring — chelak to'ldimi?
2. Limitni o'zgartiring: `rate.NewLimiter(1, 3)` (soniyada 1, sig'im 3). Xatti-harakat qanday o'zgardi? Endi burst kichikroq, tiklanish sekinroq — o'z ko'zingiz bilan ko'ring.
3. `429` javobiga `Retry-After` header'ini qo'shing va `curl -v` bilan uni ko'ring. Yaxshi client bu ma'lumot bilan nima qilishi kerak?

**Mulohaza savollari**

1. Nega token bucket real trafikka (portlashli) qat'iy "soniyada N ta"dan yaxshiroq mos keladi? Foydalanuvchi sahifa ochganda nima bo'lishini eslang.
2. Rate limit kalitini qanday tanlaysiz: IP, foydalanuvchi ID, API kalit? Har biri qaysi holatda to'g'ri? Umumiy NAT ortidagi (bir IP, ko'p foydalanuvchi) holat qanday muammo tug'diradi?
3. Limiter map'i vaqt o'tib xotirani to'ldiradi (memory leak). Buni qanday hal qilardingiz? (Maslahat: davriy tozalash, TTL, yoki LRU haqida o'ylang.)

---

## 4.3 Circuit Breaker Pattern

Modul boshidagi eng og'riqli muammo — to'lov servisi sekinlashib, **butun** TezYetkaz'ni cho'ktirgani. Bu — **kaskadli xato** (cascading failure): bitta zaif bo'g'in butun tizimni uzadi. Yechim — elektrdagi **avtomat o'chirgich** (circuit breaker)dan olingan g'oya.

Uyingizda qisqa tutashuv bo'lsa, avtomat o'chirgich **darhol** tokni uzadi — aks holda sim yonib, butun uy kuyib ketardi. U "muammoli qismni butun tizimdan ajratadi". Dasturiy **Circuit Breaker** ham xuddi shunday: agar biror servis (masalan, to'lov) ishlamay qolsa, unga qilinadigan chaqiruvlarni **darhol to'xtatadi** — kutib o'tirmasdan, tez xato qaytaradi. Shunda kutish zanjiri butun tizimni cho'ktirmaydi.

### Uch holat

Circuit breaker uch holatda bo'ladi:

1. **Closed (yopiq)** — normal holat, tok o'tadi. Chaqiruvlar servisga boradi. Breaker xatolarni sanaydi.
2. **Open (ochiq)** — xato chegarasidan oshdi (masalan, oxirgi 10 chaqiruvdan 6 tasi xato). Breaker "uziladi" — endi chaqiruvlar servisga **umuman bormaydi**, darhol xato qaytariladi ("fail fast"). Servisga dam beriladi, tizim kutib osilmaydi.
3. **Half-Open (yarim ochiq)** — biroz vaqtdan keyin breaker "sinab ko'ramizmi?" deb bitta-yarim chaqiruvni o'tkazadi. Muvaffaqiyatli bo'lsa → Closed'ga qaytadi (servis tuzaldi). Yana xato bo'lsa → Open'da qoladi (hali ham kasal).

```
   Closed  ──(ko'p xato)──►  Open  ──(vaqt o'tdi)──►  Half-Open
     ▲                                                    │
     │◄──────(sinov muvaffaqiyatli)───────────────────────┤
     └──────────────(sinov yana xato)───► Open ◄──────────┘
```

Bu naqshni Go'da yozamiz (soddalashtirilgan):

```go
// circuit_breaker.go — oddiy circuit breaker
package main

import (
	"errors"
	"sync"
	"time"
)

type Holat int

const (
	Closed Holat = iota
	Open
	HalfOpen
)

type CircuitBreaker struct {
	mu           sync.Mutex
	holat        Holat
	xatolar      int
	xatoChegara  int           // shuncha xatodan keyin ochiladi
	ochilishVaqt time.Time
	kutish       time.Duration // Open'da qancha turadi
}

func NewCircuitBreaker(chegara int, kutish time.Duration) *CircuitBreaker {
	return &CircuitBreaker{holat: Closed, xatoChegara: chegara, kutish: kutish}
}

var ErrOchiq = errors.New("circuit breaker OCHIQ — servis vaqtincha o'chirilgan")

func (cb *CircuitBreaker) Call(fn func() error) error {
	cb.mu.Lock()
	// Open holatda: kutish vaqti o'tdimi?
	if cb.holat == Open {
		if time.Since(cb.ochilishVaqt) > cb.kutish {
			cb.holat = HalfOpen // sinab ko'ramiz
		} else {
			cb.mu.Unlock()
			return ErrOchiq // FAIL FAST — servisga umuman bormaymiz
		}
	}
	cb.mu.Unlock()

	// Haqiqiy chaqiruv
	err := fn()

	cb.mu.Lock()
	defer cb.mu.Unlock()
	if err != nil {
		cb.xatolar++
		if cb.holat == HalfOpen || cb.xatolar >= cb.xatoChegara {
			cb.holat = Open // uzamiz
			cb.ochilishVaqt = time.Now()
		}
		return err
	}
	// Muvaffaqiyat — tiklanamiz
	cb.xatolar = 0
	cb.holat = Closed
	return nil
}
```

Ishlatilishi (to'lov servisini chaqirish):

```go
cb := NewCircuitBreaker(3, 5*time.Second) // 3 xatodan keyin uz, 5s dam ber

func tolovQil(cb *CircuitBreaker, summa int) error {
	return cb.Call(func() error {
		// haqiqiy to'lov servisiga HTTP chaqiruv
		return tolovServisChaqir(summa)
	})
}
```

Endi to'lov servisi o'lsa: dastlabki 3 chaqiruv xato bo'ladi, breaker **ochiladi**, keyingi chaqiruvlar `ErrOchiq` bilan **darhol** qaytadi — to'lovni kutib osilmaydi. TezYetkaz'ning "restoran ko'rish" qismi ishlab turaveradi, chunki u to'lovni kutmaydi. 5 sekunddan keyin breaker bitta sinov o'tkazadi: servis tuzalsa — normalga qaytadi. Modul boshidagi kaskadli falokat oldi olindi.

> **🔧 Kapot ostida**
>
> Circuit breaker'ning asosiy qiymati — **"fail fast" (tez yiqil)** falsafasi. Kaskadli xato nega yuz beradi? Har chaqiruvning timeout'i bor deylik, 30 sekund (3-modul). To'lov servisi o'lsa, har so'rov 30 sekund kutib, keyin xato beradi. Bu 30 sekund davomida o'sha so'rov **ulanishni, goroutine'ni, xotirani** band qiladi. Yuqori trafikda soniyasiga minglab so'rov shu 30 sekundlik kutishda "osilib" qoladi, resurslar tugaydi, va butun server — hatto to'lovga aloqasi yo'q qismi ham — cho'kadi. Circuit breaker esa: "bu servis o'lganini bilaman, 30 sekund kutib o'tirmayman, **darhol** xato qaytaraman". Resurs band bo'lmaydi. Bir kasal a'zoni ajratib, butun organizmni saqlaydi. Buni to'ldiruvchi ikki naqsh bor: **timeout** (chaqiruvni cheksiz kuttirmaslik) va **fallback** (breaker ochiq bo'lsa, xato o'rniga zaxira javob berish — masalan, "to'lov keyinroq, hozircha buyurtmani saqlab qo'yamiz").

> **⚠️ Amaliyotda**
>
> Circuit breaker'ni **noto'g'ri sozlash** uni foydasiz yoki zararli qiladi. Chegara juda past bo'lsa (masalan, 1 xatodan keyin uzish) — bitta tasodifiy xato butun servisni keraksiz o'chiradi (false positive). Juda baland bo'lsa — kaskadli xato baribir yuz beradi, breaker kech qoladi. Kutish vaqti juda qisqa bo'lsa — hali tuzalmagan servisga tez-tez uriladi. Yana muhim nuqta: **hamma xatoni bir xil sanamaslik** kerak. `500` (server o'ldi) — breaker'ni ochishga arziydi. `400` (client noto'g'ri so'rov yubordi) — bu servisning aybi emas, buni sanash breaker'ni noto'g'ri ochadi. To'g'ri circuit breaker faqat servisning **haqiqiy nosozlik** belgilarini (timeout, `5xx`, ulanish rad etilishi) sanaydi. Real loyihalarda tayyor kutubxona (`sony/gobreaker` Go'da) ishlatiladi — u bu nozikliklarni hisobga olgan.

### 📝 O'zingizni sinang

**Test**

1. Circuit breaker qaysi muammoni hal qiladi?
   A) Sekin DNS
   B) Kaskadli xato — bitta o'lgan servis butun tizimni cho'ktirishini
   C) SQL injection
   D) TLS handshake

2. Circuit breaker "Open" holatda nima qiladi?
   A) Chaqiruvni servisga yuboradi
   B) Chaqiruvni servisga yubormasdan, darhol xato qaytaradi (fail fast)
   C) Serverni o'chiradi
   D) Kutadi

3. "Half-Open" holat nima uchun?
   A) Yarim tezlikda ishlash
   B) Vaqt o'tgach, servis tuzalganini bitta sinov chaqiruv bilan tekshirish
   C) Xatoni yashirish
   D) Rate limit

4. "Fail fast" falsafasi nega kaskadli xatoni oldini oladi?
   A) Serverni tezlashtiradi
   B) O'lgan servisni kutib resurslarni (goroutine, ulanish) band qilmaydi
   C) Shifrlaydi
   D) DNS cache qiladi

5. Circuit breaker qaysi xatoni sanamasligi kerak?
   A) `500` (server o'ldi)
   B) Timeout
   C) `400` (client noto'g'ri so'rov — servisning aybi emas)
   D) Ulanish rad etilishi

**Amaliy topshiriq**

1. `circuit_breaker.go`'ni to'liq qilib, "gohida xato beradigan" soxta servis funksiyasi bilan sinang: dastlab har doim xato qaytaruvchi funksiya bering. Necha chaqiruvdan keyin breaker ochildi (`ErrOchiq` chiqdi)? Loglar bilan holat o'zgarishini kuzating.
2. Soxta servisni "5 sekunddan keyin tuzaladigan" qiling. Breaker ochilgach, 5 sekund kuting, keyin yana chaqiring. Half-Open → Closed o'tishini ko'rdingizmi?
3. Circuit breaker'ga **fallback** qo'shing: breaker ochiq bo'lganda `ErrOchiq` o'rniga "to'lov keyinroq amalga oshiriladi, buyurtma saqlandi" degan zaxira javob bersin. Bu foydalanuvchi tajribasini qanday yaxshilaydi?

**Mulohaza savollari**

1. Circuit breaker, timeout va fallback — uchtasi birgalikda ishlaydi. Har biri qanday rol o'ynaydi va nega uchtasi ham kerak?
2. Chegara va kutish vaqtini qanday tanlaysiz? Juda past/baland chegara, juda qisqa/uzun kutish — har biri qanday muammo tug'diradi?
3. Modul boshidagi TezYetkaz falokatini eslang. Circuit breaker + timeout bo'lganda, to'lov servisi o'lganda nima bo'lardi? "Restoran ko'rish" ishlab turarmidi?

---

## 4.4 0dan Proxy quramiz

Modulning cho'qqisi. Butun modul bilimini — reverse proxy, load balancing, rate limiting, circuit breaker — bitta ishlaydigan dasturga jamlaymiz. Bu — TezYetkaz'ning "qabulxonasi": tashqi dunyo bilan orqadagi serverlar orasidagi aqlli darvoza.

Arxitektura:

```
                 ┌─────────────────────────────────┐
   Client ──────►│         BIZNING PROXY            │
                 │  1. Rate limit (IP bo'yicha)     │
                 │  2. Load balance (round-robin)   │──► Server 1 (:9001)
                 │  3. Circuit breaker (har server) │──► Server 2 (:9002)
                 │  4. X-Forwarded-For qo'shish      │──► Server 3 (:9003)
                 └─────────────────────────────────┘
```

Kodni bosqichma-bosqich yig'amiz. To'liq, ishlaydigan proxy:

```go
// tez_proxy.go — 0dan reverse proxy (load balance + rate limit + circuit breaker)
package main

import (
	"fmt"
	"net/http"
	"net/http/httputil"
	"net/url"
	"sync"
	"sync/atomic"
	"time"

	"golang.org/x/time/rate"
)

// --- Orqa server + uning circuit breaker'i ---
type OrqaServer struct {
	url     *url.URL
	proxy   *httputil.ReverseProxy
	xatolar int32 // atomic
	ochiq   int32 // 0=closed, 1=open (atomic)
	ochVaqt int64 // unix nano (atomic)
}

const (
	xatoChegara = 3
	cbKutish    = 5 * time.Second
)

func (s *OrqaServer) sog() bool {
	if atomic.LoadInt32(&s.ochiq) == 1 {
		// Open — kutish vaqti o'tdimi?
		if time.Since(time.Unix(0, atomic.LoadInt64(&s.ochVaqt))) > cbKutish {
			atomic.StoreInt32(&s.ochiq, 0) // half-open sifatida sinaymiz
			return true
		}
		return false
	}
	return true
}

func (s *OrqaServer) xatoQayd() {
	if atomic.AddInt32(&s.xatolar, 1) >= xatoChegara {
		atomic.StoreInt32(&s.ochiq, 1)
		atomic.StoreInt64(&s.ochVaqt, time.Now().UnixNano())
	}
}

func (s *OrqaServer) muvaffaqiyat() {
	atomic.StoreInt32(&s.xatolar, 0)
	atomic.StoreInt32(&s.ochiq, 0)
}

// --- Load balancer ---
type Balancer struct {
	serverlar []*OrqaServer
	joriy     uint32 // atomic, round-robin uchun
}

func (b *Balancer) keyingiSog() *OrqaServer {
	n := len(b.serverlar)
	for i := 0; i < n; i++ {
		idx := atomic.AddUint32(&b.joriy, 1) % uint32(n)
		s := b.serverlar[idx]
		if s.sog() {
			return s
		}
	}
	return nil // hammasi o'lik
}

// --- Rate limiter (IP bo'yicha) ---
var (
	limiterlar = make(map[string]*rate.Limiter)
	limMu      sync.Mutex
)

func getLimiter(ip string) *rate.Limiter {
	limMu.Lock()
	defer limMu.Unlock()
	if l, bor := limiterlar[ip]; bor {
		return l
	}
	l := rate.NewLimiter(10, 20)
	limiterlar[ip] = l
	return l
}

func main() {
	manzillar := []string{"http://localhost:9001", "http://localhost:9002", "http://localhost:9003"}
	bal := &Balancer{}
	for _, m := range manzillar {
		u, _ := url.Parse(m)
		s := &OrqaServer{url: u, proxy: httputil.NewSingleHostReverseProxy(u)}
		// Orqa server o'lsa — circuit breaker'ni xabardor qilamiz
		s.proxy.ErrorHandler = func(w http.ResponseWriter, r *http.Request, err error) {
			s.xatoQayd()
			http.Error(w, "Orqa server javob bermadi", http.StatusBadGateway) // 502
		}
		bal.serverlar = append(bal.serverlar, s)
	}

	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		// 1. Rate limit
		if !getLimiter(r.RemoteAddr).Allow() {
			http.Error(w, "Juda ko'p so'rov", http.StatusTooManyRequests) // 429
			return
		}
		// 2. Load balance + circuit breaker
		srv := bal.keyingiSog()
		if srv == nil {
			http.Error(w, "Barcha serverlar band", http.StatusServiceUnavailable) // 503
			return
		}
		// 3. X-Forwarded-For
		r.Header.Set("X-Forwarded-For", r.RemoteAddr)
		// 4. Uzatamiz (muvaffaqiyatni response'dan bilamiz — soddalik uchun shu yerda)
		srv.muvaffaqiyat()
		fmt.Printf("→ %s ga uzatildi\n", srv.url)
		srv.proxy.ServeHTTP(w, r)
	})

	fmt.Println("TezYetkaz proxy :8080 da (LB + rate limit + circuit breaker)...")
	http.ListenAndServe(":8080", nil)
}
```

Sinash uchun uchta oddiy orqa server kerak. Bittasini yozamiz (portni argumentdan oladi):

```go
// orqa.go — oddiy orqa server
package main

import (
	"fmt"
	"net/http"
	"os"
)

func main() {
	port := os.Args[1] // masalan "9001"
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Salom! Men %s serveriman. XFF: %s\n", port, r.Header.Get("X-Forwarded-For"))
	})
	fmt.Printf("Orqa server :%s da\n", port)
	http.ListenAndServe(":"+port, nil)
}
```

Uch terminalda orqa serverlarni ishga tushiring:

```bash
go run orqa.go 9001 &
go run orqa.go 9002 &
go run orqa.go 9003 &
go run tez_proxy.go
```

Endi so'rov yuboring:

```bash
for i in $(seq 1 6); do curl -s http://localhost:8080/; done
```

Natija — round-robin ishlab, so'rovlar taqsimlanadi:

```
Salom! Men 9002 serveriman. XFF: 127.0.0.1:54xxx
Salom! Men 9003 serveriman. XFF: 127.0.0.1:54xxx
Salom! Men 9001 serveriman. XFF: 127.0.0.1:54xxx
Salom! Men 9002 serveriman. XFF: 127.0.0.1:54xxx
Salom! Men 9003 serveriman. XFF: 127.0.0.1:54xxx
Salom! Men 9001 serveriman. XFF: 127.0.0.1:54xxx
```

Endi **bitta serverni o'ldiring** (`:9002` terminalida Ctrl+C). Yana so'rov yuboring — circuit breaker `:9002`ni bir necha xatodan keyin "ochiq" deb belgilaydi va uni **chetlab o'tadi**, faqat sog' serverlarga (`:9001`, `:9003`) yuboradi. Client hech qanday xato ko'rmaydi. Mana — himoya, load balancing va o'z-o'zini davolash bir joyda.

> **🔧 Kapot ostida**
>
> Bizning proxy `atomic` operatsiyalarni (`atomic.AddInt32`, `LoadInt32`) ishlatadi, oddiy `+1` emas. Nega? Chunki proxy **bir vaqtda minglab goroutine**da so'rovlarni qayta ishlaydi (2-modul: `net/http` har so'rovni alohida goroutine'da yuritadi). Agar ikki goroutine bir vaqtda `s.xatolar++` qilsa — bu **race condition**: ikkalasi eski qiymatni o'qib, bittaga oshirib, bir xil natijani yozadi, ya'ni bitta oshish yo'qoladi. Xatolar noto'g'ri sanaladi, circuit breaker noto'g'ri ishlaydi. `atomic` operatsiyalar bu amalni "bo'linmas" (atomik) qiladi — kimdir oralab kirolmaydi. Load balancer'dagi `joriy` hisoblagich ham shu sabab atomic — aks holda ikki so'rov bir serverga ketib, round-robin buzilardi. Yuqori parallellikdagi infratuzilma kodida race condition — eng nozik va eng ko'p uchraydigan xato. `go run -race` bilan ularni topish mumkin.

> **⚠️ Amaliyotda**
>
> Biz 0dan proxy qurdik — bu o'rganish uchun bebaho. Lekin ishlab chiqarishda **Nginx, HAProxy, Envoy** yoki cloud load balancer ishlatiladi, o'z proxy'ngiz emas. Nega? Chunki real proxy son-sanoqsiz nozik holatni hal qiladi: graceful shutdown (ishlab turgan so'rovlarni uzmasdan yangilanish), health check (serverlarni faol so'rov bilan tekshirish, xato kutmasdan), sticky session, HTTP/2 va gRPC, WebSocket'ni to'g'ri uzatish (5-modul), qayta urinish (retry) siyosati, kuzatuv (metrics), va yuz xil xavfsizlik detali. Bularning har birini to'g'ri qilish — yillar mehnati. 2-moduldagi "kapotni bil, lekin qayta ixtiro qilma" qoidasi bu yerda ham amal qiladi: endi Nginx sizga sehr emas — siz uning ichida nima borligini bilasiz, uni to'g'ri sozlay olasiz, muammoni tez topasiz. Bu — bilim bilan ishlatishning farqi.

### 📝 O'zingizni sinang

**Test**

1. Bizning proxy so'rovni qanday tartibda qayta ishlaydi?
   A) Load balance → rate limit → uzatish
   B) Rate limit → load balance (circuit breaker bilan) → X-Forwarded-For → uzatish
   C) Uzatish → rate limit → circuit breaker
   D) Circuit breaker → uzatish → rate limit

2. Nega proxy kodida `atomic` operatsiyalar ishlatiladi?
   A) Tezlik uchun
   B) Proxy minglab goroutine'da parallel ishlaydi — race condition'dan himoya
   C) Xotira tejash uchun
   D) Shifrlash uchun

3. Bitta orqa server o'lsa nima bo'ladi?
   A) Butun proxy o'chadi
   B) Circuit breaker uni "ochiq" deb belgilab chetlab o'tadi, sog' serverlarga yuboradi
   C) Client `500` ko'radi
   D) Rate limit oshadi

4. Barcha orqa server o'lsa proxy qaysi status qaytaradi?
   A) `429`
   B) `503 Service Unavailable`
   C) `200`
   D) `404`

5. Nega ishlab chiqarishda o'z proxy'ngizni emas, Nginx/HAProxy ishlatasiz?
   A) O'z proxy sekin
   B) Real proxy son-sanoqsiz nozik holatni (health check, graceful shutdown, retry, WebSocket...) hal qiladi
   C) Go proxy yoza olmaydi
   D) Nginx tekin

**Amaliy topshiriq**

1. To'liq tizimni ishga tushiring (3 orqa server + proxy). 6 ta so'rov yuborib, round-robin taqsimotni ko'ring. Endi `:9002`ni o'ldiring va yana yuboring — proxy uni chetlab o'tdimi? Client xato ko'rdimi?
2. `go run -race tez_proxy.go` bilan ishga tushirib, ko'p parallel so'rov yuboring (`for i in $(seq 1 100); do curl -s http://localhost:8080/ & done`). Race detector biror ogohlantirish berdimi? (Agar bersa — atomic to'g'ri ishlatilmagan joy bor.)
3. Proxy'ga oddiy **health check** qo'shing: har 5 sekundda har orqa serverga `GET /health` yuborib, javob bermasa uni "o'lik" deb belgilang (circuit breaker'ni xato kutmasdan). Bu real proxy'larning muhim xususiyati.

**Mulohaza savollari**

1. Bu proxy modulning to'rt mavzusini (proxy, LB, rate limit, circuit breaker) birlashtiradi. Har biri qaysi muammoni (modul boshidagi TezYetkaz muammolarini eslang) hal qiladi?
2. Race condition nima va nega u infratuzilma kodida ayniqsa xavfli? `atomic` uni qanday hal qiladi? (`go run -race` bu yerda qanday yordam beradi?)
3. Health check (faol tekshirish) va circuit breaker (xatoni sanash) — ikkalasi ham "o'lik server"ni aniqlaydi. Farqi nima, va nega ikkalasi ham kerak?

---

## Xulosa

- **Proxy** — vositachi. **Forward proxy** client tomonida (clientni yashiradi), **reverse proxy** server tomonida (serverlarni yashiradi). TezYetkaz'ga reverse proxy kerak: load balancing, TLS termination, yagona kirish nuqtasi, serverlarni yashirish. `X-Forwarded-For` — orqa serverga haqiqiy client IP'sini yetkazadi (lekin faqat ishonchli proxy'dan qabul qiling).
- **Rate limiting** — bir manbadan so'rovlar sonini cheklaydi (`429`). **Token bucket** eng ommabop: o'rtacha tezlik + portlash (burst) imkoni. To'g'ri kalit (client IP/foydalanuvchi, proxy IP emas), `Retry-After` header, map'ni tozalash — muhim tafsilotlar. **Throttling** — rad etish o'rniga sekinlashtirish.
- **Circuit breaker** — kaskadli xatoni oldini oladi. Uch holat: Closed (normal), Open (fail fast — o'lik servisga bormaydi), Half-Open (sinov). "Fail fast" falsafasi resurslarni o'lik servisni kutishga sarflamaydi. Timeout va fallback bilan birga ishlaydi. Faqat haqiqiy nosozlikni (`5xx`, timeout) sanang, `4xx`ni emas.
- **0dan proxy** — hammasi bir joyda: rate limit → load balance (round-robin + circuit breaker) → X-Forwarded-For → uzatish. Parallellik uchun `atomic` (race condition'dan himoya). O'rganish uchun ajoyib, lekin ishlab chiqarishda Nginx/HAProxy — ular yuz xil nozik holatni hal qiladi.
- Umumiy tamoyil: himoya va ishonchlilik kod ichida emas, ko'pincha **infratuzilma qatlamida** (proxy) markazlashadi. Kapotni bil — qayta ixtiro qilma.

## 🏁 Modul yakuniy sinovi

**Test**

1. Forward va reverse proxy farqini "kim kimni yashiradi" nuqtai nazaridan tushuntiring.
2. Reverse proxy TezYetkaz'ga qanday beshta foyda beradi? Har birini ayting.
3. `X-Forwarded-For` nega kerak va nega unga ko'r-ko'rona ishonish xavfli? "Ishonchli proxy" buni qanday hal qiladi?
4. Token bucket algoritmini tushuntiring. "Burst" nima va nega u real trafikka mos?
5. Rate limit kalitini `RemoteAddr` (proxy IP) qilib qo'ysangiz qanday muammo bo'ladi?
6. `429` javobiga nega `Retry-After` qo'shish muhim?
7. Kaskadli xato nima? Modul boshidagi TezYetkaz to'lov falokatini shu tushuncha bilan tushuntiring.
8. Circuit breaker'ning uch holatini va o'tishlarini ayting.
9. "Fail fast" falsafasi nega resurslarni tejaydi? Timeout bilan qanday bog'liq?
10. Circuit breaker nega `500`ni sanashi, lekin `400`ni sanamasligi kerak?
11. Race condition nima va nega yuqori parallellikdagi proxy kodida xavfli? `atomic` qanday yordam beradi?
12. Nega ishlab chiqarishda o'z proxy'ngizni emas, Nginx/HAProxy'ni ishlatasiz? Bu 2-moduldagi qaysi qoidaga o'xshaydi?

**Mini-loyiha**

Bu modulning `tez_proxy.go`'sini to'liq, ishlab chiqarishga yaqinroq holatga keltiring:

1. **Load balancing:** Round-robin'ni ishlating, keyin **least connections**ga o'zgartiring (har serverning aktiv so'rovlar sonini `atomic` bilan sanang, eng kam bandiga yuboring). Ikki usulni taqqoslang.
2. **Rate limiting:** IP bo'yicha token bucket qo'shing. `429`ga `Retry-After` qo'shing. Limiter map'ini **tozalaydigan** (5 daqiqa faol bo'lmagan IP'ni o'chiruvchi) fon goroutine qo'shing (memory leak'ni oldini oling).
3. **Circuit breaker:** Har orqa serverga circuit breaker qo'ying. Bitta serverni o'ldirib, proxy uni chetlab o'tishini, keyin qayta yoqib, tiklanishini (half-open → closed) ko'rsating.
4. **Health check:** Har 5 sekundda orqa serverlarga `GET /health` yuborib, faol tekshiruv qo'shing.
5. **X-Forwarded-For:** Faqat ishonchli manbadan qabul qiling, orqa serverda haqiqiy client IP'ni loglang.

Har bir qismni sinang: yovuz botni (`for` sikl bilan ko'p so'rov) rate limit to'xtatdimi? Server o'lganda circuit breaker chetlab o'tdimi? `go run -race` toza chiqdimi? Yakunda arxitektura diagrammasi va "qaysi mexanizm qaysi muammoni hal qiladi" jadvalini yozing. Keyingi modulda bu proxy orqali **real-vaqtli WebSocket** trafikni o'tkazamiz va tunneling quramiz — infratuzilmani jonli aloqa bilan bog'laymiz.
