# Modul 2 — Transport Layer: ma'lumot qanday yetib boradi

O'tgan modulda `http.ListenAndServe(":8080", nil)` deb yozdik va sehr sodir bo'ldi — server so'rovlarni qabul qila boshladi. Lekin `:8080` nima? "Tinglash" (listen) aslida qanday amal? Server bir vaqtning o'zida ming mijozni qanday eshitadi? Bu savollarga "sehr" deb javob berib bo'lmaydi — professional muhandis kapotni ochib ko'radi.

Bir vaqtlar TezYetkaz jamoasi kuryerlarning joylashuvini serverga har sekundda yuborishni yo'lga qo'ydi. Ular buni oddiy HTTP `POST` orqali qildi. Boshida yaxshi ishladi. Kuryerlar soni 50 tadan 5000 taga yetganda, server bo'g'ila boshladi — har bir joylashuv uchun to'liq TCP ulanish ochish, TLS handshake qilish, keyin yopish... bu shunchaki bitta koordinata yuborish uchun juda qimmat edi. Muammoning ildizi shu modulda: ular **noto'g'ri transport protokolini** tanlagan edi. Kuryer joylashuvi kabi "bittasi yo'qolsa ham falokat emas, lekin tez kelishi shart" bo'lgan ma'lumot uchun TCP emas, UDP kerak edi.

Bu modulda biz Application qatlamidan pastga, **Transport qatlamiga** tushamiz. Bu yerda ikkita katta o'yinchi bor: **TCP** (ishonchli, tartibli, lekin og'irroq) va **UDP** (yengil, tez, lekin kafolatsiz). Ular ostida esa **socket** — dasturchi tarmoqqa ulanadigan "rozetka" turadi. Shu modul oxirida biz `net/http`ni butunlay chetga surib, TezYetkaz HTTP serverini **noldan, faqat `net` paketi (ya'ni xom socket) ustida** quramiz. Shundan keyin `ListenAndServe` sizga hech qachon sehr bo'lib ko'rinmaydi.

---

## 2.1 Socket va connection'lar: tarmoqning rozetkasi

Devordagi elektr rozetkasini tasavvur qiling. U — jihoz bilan elektr tarmog'i orasidagi standart ulanish nuqtasi. Choynak ham, kompyuter ham, changyutgich ham — hammasi bir xil rozetkaga ulanadi, ichida nima borligini bilishi shart emas. **Socket** — tarmoq uchun aynan shunday rozetka: dasturingiz bilan tarmoq (kernel) orasidagi standart ulanish nuqtasi. Dastur socketga ma'lumot yozadi — u simdan chiqib ketadi; socketdan o'qiydi — tarmoqdan kelgan ma'lumotni oladi.

Socketni aniqlash uchun ikki narsa kerak: **IP manzil** (qaysi kompyuter) va **port** (o'sha kompyuterdagi qaysi dastur). IP — bu binoning manzili, port — o'sha binodagi xonadon raqami. `185.74.5.10:8080` degani: `185.74.5.10` kompyuteridagi `8080`-portni tinglayotgan dastur.

> Socket — dastur bilan tarmoq orasidagi ulanish nuqtasi, `IP:port` juftligi bilan aniqlanadi. Bitta **connection** (ulanish) esa to'rt narsa bilan noyob aniqlanadi: manba IP, manba port, manzil IP, manzil port.

Nega portlar kerak? Chunki bitta kompyuterda bir vaqtda ko'p dastur ishlaydi: veb-server (`:443`), pochta (`:25`), ma'lumotlar bazasi (`:5432`). Simdan kelgan paket qaysi dasturga tegishli ekanini kernel port raqamiga qarab ajratadi. Ba'zi portlar standartlashgan (kelishilgan): HTTP — `80`, HTTPS — `443`, SSH — `22`, PostgreSQL — `5432`. Shuning uchun `https://tezyetkaz.uz` yozsangiz, brauzer avtomatik `443`-portga uriladi.

Bitta connection'ni to'rtlik (manba IP, manba port, manzil IP, manzil port) aniqlashi — juda muhim tushuncha. Shu tufayli sizning brauzeringiz bitta serverga bir vaqtda o'nlab ulanish ocha oladi: har birining manba porti har xil, demak har biri alohida connection.

Keling, xom socket bilan gaplashamiz. Avval **server** — u socket ochib, tinglaydi:

```go
// echo_server.go — xom TCP socket serveri
package main

import (
	"bufio"
	"fmt"
	"net"
)

func main() {
	// 1. Socket ochamiz va :9000 portni tinglaymiz
	listener, err := net.Listen("tcp", ":9000")
	if err != nil {
		fmt.Println("Listen xatosi:", err)
		return
	}
	defer listener.Close()
	fmt.Println("Echo server :9000 da tinglayapti...")

	for {
		// 2. Yangi ulanishni kutamiz (bloklaydi)
		conn, err := listener.Accept()
		if err != nil {
			continue
		}
		fmt.Println("Yangi ulanish:", conn.RemoteAddr())

		// 3. Har bir ulanishni alohida goroutine'da xizmat qilamiz
		go handle(conn)
	}
}

func handle(conn net.Conn) {
	defer conn.Close()
	scanner := bufio.NewScanner(conn)
	for scanner.Scan() {
		matn := scanner.Text()
		// Kelgan matnni qaytarib yuboramiz (echo)
		fmt.Fprintf(conn, "Sen dedingki: %s\n", matn)
	}
}
```

Serverni ishga tushiring:

```bash
go run echo_server.go
```

Boshqa terminalda `nc` (netcat) — xom socket clienti — bilan ulaning:

```bash
nc localhost 9000
```

Endi biror narsa yozib Enter bosing:

```
Salom
Sen dedingki: Salom
TezYetkaz
Sen dedingki: TezYetkaz
```

Mana — siz HTTP'siz, xom socket ustida ikki dastur suhbatini qurdingiz. Bu — internetdagi barcha aloqaning eng quyi qatlamiga eng yaqin joy. HTTP ham, aslida, xuddi shu socket ustidan yuboriladigan matn edi (esingizdami, 1.2'da `curl -v` bergan matn).

> **🔧 Kapot ostida**
>
> `listener.Accept()` chaqirilganda dastur "bloklanadi" — ya'ni to'xtab, yangi ulanish kelguncha kutadi. Lekin bu kutish CPU'ni yemaydi (bu `while(true)` bo'sh sikl EMAS). Kapot ostida kernel bitta **accept queue** (navbat) yuritadi: tarmoqdan yangi ulanish so'rovi kelganda, kernel uni shu navbatga qo'yadi va sizning dasturingizni "uyg'otadi". Dastur uxlab yotgan holatda CPU sarflamaydi. `net.Listen` chaqirganingizda kernelda `listen()` tizim chaqiruvi ishlaydi va aynan shu navbat yaratiladi — navbat sig'imi (backlog) cheklangan. Agar server ulanishlarni `Accept` qilishga ulgurmasa, navbat to'lib toshadi va yangi ulanishlar rad etila boshlaydi. Yuqori yuklamali serverlarda `Accept`ni tez qilish — hayotiy.

Yuqoridagi kodda eng muhim qator — `go handle(conn)`. Har bir yangi ulanishni alohida **goroutine**da (Go'ning yengil oqimi) xizmat qilamiz. Shuning uchun bitta server bir vaqtda mingta clientni bemalol eshita oladi — bittasi bilan gaplashib turgan payt boshqasi kutib qolmaydi. Ofitsiant misolida: har bir stolga alohida yordamchi biriktirilgani kabi.

> **⚠️ Amaliyotda**
>
> `go handle(conn)` cheksiz goroutine yaratishga yo'l qo'yadi. Agar biror yovuz niyatli client million ulanish ochsa, million goroutine tug'iladi va server xotirasi tugab, qulaydi. Bu — DoS hujumiga ochiq eshik (3-modulda batafsil). Ishlab chiqarishda ulanishlar sonini cheklash kerak: semaphore (buferlangan channel) yoki `netutil.LimitListener` bilan. Yana bir tez-tez uchraydigan xato — `conn.Close()`ni unutish. Har bir yopilmagan ulanish fayl deskriptorini (file descriptor) band qiladi; ular tugasa, server yangi ulanish qabul qila olmay qoladi (`too many open files`). `defer conn.Close()` — har socketning birinchi qatori bo'lsin.

### 📝 O'zingizni sinang

**Test**

1. Socket nima bilan noyob aniqlanadi?
   A) Faqat IP manzil bilan
   B) Faqat port bilan
   C) `IP:port` juftligi bilan
   D) Domen nomi bilan

2. HTTPS uchun standart port qaysi?
   A) 80
   B) 8080
   C) 443
   D) 22

3. `listener.Accept()` chaqirilganda va ulanish yo'q bo'lsa nima bo'ladi?
   A) Dastur xato beradi
   B) CPU'ni 100% yeb, sikl aylanadi
   C) Dastur bloklanadi (CPU'siz kutadi), kernel uni ulanish kelganda uyg'otadi
   D) Dastur to'xtaydi

4. Bitta connection'ni noyob aniqlash uchun nechta narsa kerak?
   A) 2 (IP va port)
   B) 4 (manba IP+port, manzil IP+port)
   C) 1 (faqat IP)
   D) 3 (IP, port, protokol)

5. `go handle(conn)`dagi `go` nima uchun?
   A) Serverni tezlashtirish uchun
   B) Har ulanishni alohida oqimda xizmat qilib, boshqalar kutib qolmasligi uchun
   C) Xatolarni ushlash uchun
   D) Portni ochish uchun

**Amaliy topshiriq**

1. `echo_server.go`'ni o'zgartiring: agar client `vaqt` deb yozsa, server unga joriy vaqtni qaytarsin (`time.Now()`). `chiq` deb yozsa, ulanishni yopsin. Boshqa matnlarni oldingidek echo qilsin.
2. Serverni ishga tushirib, **ikkita** terminalda bir vaqtda `nc localhost 9000` bilan ulaning. Ikkalasi ham bir vaqtda ishlayaptimi? Server terminalida ikkita "Yangi ulanish" ko'rinishi kerak. Bu goroutine'lar tufayli.
3. `ss -tlnp` yoki `netstat -tlnp` buyrug'i bilan kompyuteringizda hozir qaysi portlar tinglanayotganini ko'ring. Serveringiz ishlab turgan paytda `:9000` ro'yxatda bormi?

**Mulohaza savollari**

1. Nega bitta kompyuterda portlar kerak? IP manzilning o'zi yetarli bo'lmasmidi?
2. Bir vaqtda bitta serverga million ulanish kelsa, faqat goroutine yetarlimi? Yana qanday resurslar tugab qolishi mumkin (fayl deskriptorlari, RAM, port raqamlari)?
3. Socket "rozetka"ga o'xshaydi. Bu o'xshatishning qayeri to'g'ri, qayeri chala? (Rozetkadan bir tomonlama elektr keladi, socket ikki tomonlama...)

---

## 2.2 TCP: ishonchli pochta xizmati

Muhim shartnomani pochta orqali jo'natayotganingizni tasavvur qiling. Siz oddiy xat tashlab qo'ymaysiz — **buyurtma xat** (registered mail) jo'natasiz: pochta uni yetkazganini tasdiqlaydi, yo'qolsa qayta yuboradi, sahifalari tartib bilan yetib boradi. Sekinroq, qimmatroq, lekin **ishonchli**. Bu — **TCP** (Transmission Control Protocol).

TCP internetning ishonchli ish otidir. Veb-sahifa, fayl yuklash, email, ma'lumotlar bazasi — ma'lumotning har bir biti to'g'ri va tartibda yetib borishi shart bo'lgan hamma joyda TCP ishlatiladi. TCP quyidagilarni kafolatlaydi:

1. **Yetkazish kafolati** — yuborilgan har bir bayt yetib boradi (yoki xato qaytariladi). Yo'qolgan paketlar qayta yuboriladi.
2. **Tartib kafolati** — baytlar aynan yuborilgan tartibda yetkaziladi. Simda ular aralashib ketsa ham, TCP ularni to'g'ri joyiga terib beradi.
3. **Xatolarni tekshirish** — buzilgan (corrupted) ma'lumot aniqlanadi va qayta so'raladi.
4. **Oqim boshqaruvi** (flow control) — tez yuboruvchi sekin qabul qiluvchini bosib ketmaydi.

> TCP — ishonchli, tartibli, ulanishga asoslangan (connection-oriented) transport protokoli. Ma'lumotni yuborishdan oldin ikki tomon "qo'l berib" (handshake) rasmiy ulanish o'rnatadi.

TCP'ning eng mashhur qismi — **three-way handshake** (uch qadamli qo'l berish). Ma'lumot yuborishdan oldin client va server uch xabar almashib, ulanishni ochadi. Xuddi telefonda gaplashishdan oldingi salomlashish kabi:

```
Client ──── SYN ───────────>  Server   ("Salom, gaplashsak bo'ladimi? Mening raqamim: X")
Client <─── SYN-ACK ────────  Server   ("Bo'ladi! Meniki: Y, sening X'ingni oldim")
Client ──── ACK ───────────>  Server   ("Zo'r, sening Y'ingni oldim. Boshladik!")
```

Bu uchta xabardan keyingina haqiqiy ma'lumot oqa boshlaydi. Shu sabab TCP ulanishi ochilishi biroz vaqt oladi — kamida bir marta borib-kelish (round-trip). Serveringiz Amerikada, siz Toshkentda bo'lsangiz, faqat handshake'ning o'ziga 200 millisekund ketishi mumkin. Aynan shu kechikish tufayli TCP'ni har safar ochib-yopish qimmat — modul boshidagi TezYetkaz muammosining ildizi shu edi.

`echo_server.go`'ni eslang — u allaqachon TCP server edi (`net.Listen("tcp", ...)`). Endi TCP handshake'ni o'z ko'zimiz bilan ko'ramiz. Serverni ishga tushiring, keyin boshqa terminalda:

```bash
sudo tcpdump -i lo -n 'port 9000' &
nc localhost 9000
```

Ulanish ochilishi bilan `tcpdump` handshake'ni ko'rsatadi:

```
IP 127.0.0.1.54xxx > 127.0.0.1.9000: Flags [S], seq 1000        # SYN
IP 127.0.0.1.9000 > 127.0.0.1.54xxx: Flags [S.], seq 5000, ack 1001  # SYN-ACK
IP 127.0.0.1.54xxx > 127.0.0.1.9000: Flags [.], ack 5001        # ACK
```

Mana — `[S]` (SYN), `[S.]` (SYN-ACK), `[.]` (ACK). Kitobdagi diagramma o'z kompyuteringizda jonlandi. `seq` va `ack` raqamlariga e'tibor bering — bu **sequence number**lar. Har bir bayt raqamlanadi; shu raqamlar orqali TCP qaysi bayt yetdi, qaysi biri yo'qoldi, qaysisi qayta kerak — hammasini kuzatadi.

Ma'lumot yuborishni Go'da yozamiz — client sifatida TCP ulanib, xabar yuboramiz:

```go
// tcp_client.go — xom TCP client
package main

import (
	"bufio"
	"fmt"
	"net"
	"time"
)

func main() {
	// TCP ulanish ochamiz (bu yerda three-way handshake sodir bo'ladi!)
	conn, err := net.DialTimeout("tcp", "localhost:9000", 5*time.Second)
	if err != nil {
		fmt.Println("Ulanish xatosi:", err)
		return
	}
	defer conn.Close()

	// Xabar yuboramiz
	fmt.Fprintln(conn, "Assalomu alaykum, TCP!")

	// Javobni o'qiymiz
	javob, _ := bufio.NewReader(conn).ReadString('\n')
	fmt.Print("Serverdan javob: ", javob)
}
```

`echo_server.go` ishlab turganda:

```bash
go run tcp_client.go
```

```
Serverdan javob: Sen dedingki: Assalomu alaykum, TCP!
```

`net.Dial` chaqirilgan lahzada uch qadamli handshake avtomatik bo'lib o'tdi, keyin ma'lumot oqdi, `defer conn.Close()` esa ulanishni tartibli yopdi (yopish ham o'z "qo'l berishi" bilan — FIN/ACK).

> **🔧 Kapot ostida**
>
> TCP ma'lumotni "paket-paket" emas, **oqim (stream)** sifatida ko'rsatadi — lekin bu illyuziya. Aslida ma'lumot **segment**larga bo'linib yuboriladi, har birining hajmi **MSS** (Maximum Segment Size) bilan cheklangan (odatda ~1460 bayt, Ethernet MTU'siga bog'liq). Sizning "Assalomu alaykum" xabaringiz kichkina — bir segmentga sig'adi. Lekin 10 MB fayl yuborsangiz, TCP uni minglab segmentga bo'ladi, har biriga sequence number qo'yadi, yuboradi, har biriga ACK kutadi, yo'qolganini qayta yuboradi va qabul qiluvchida hammasini to'g'ri tartibda yig'adi. Buning ustiga **sliding window** mexanizmi bor: TCP hamma segmentga birma-bir ACK kutib o'tirmaydi — bir necha segmentni oldindan yuborib, ACK'larni parallel kutadi. Window kattaligi tarmoq holatiga qarab o'zgaradi. Mana shu murakkablik "ishonchli oqim" illyuziyasi ostida yashiringan — siz `conn.Write([]byte(...))` deysiz, TCP qolganini o'zi hal qiladi.

TCP'ning yana bir muhim mexanizmi — **congestion control** (tirbandlik boshqaruvi). Amir Temur ko'chasida tirbandlik bo'lsa, aqlli haydovchi gaz bermaydi — sekinlaydi. TCP ham shunday: agar paketlar yo'qola boshlasa (tarmoq tiqilib qolgani belgisi), TCP yuborish tezligini kamaytiradi, keyin asta-sekin oshiradi. Bu tufayli internet umuman "qulab tushmaydi" — millionlab TCP ulanishlar bir-birini bosib ketmaslik uchun o'zini o'zi tartibga soladi.

> **⚠️ Amaliyotda**
>
> Modul boshidagi TezYetkaz muammosini eslang: har bir kuryer joylashuvi uchun yangi TCP ulanish ochish. Har ulanish = handshake (bir round-trip), TLS bo'lsa yana ikki round-trip, keyin yopish. Bitta koordinata (20 bayt) uchun yuzlab bayt "byurokratiya" va yuzlab millisekund kechikish. To'g'ri yechim ikkita: (1) ulanishni **qayta ishlatish** — bir marta ochib, ustidan ko'p xabar yuborish (HTTP `keep-alive` shuni qiladi); (2) bu turdagi ma'lumot uchun TCP o'rniga **UDP** ishlatish (keyingi bo'lim). Ko'p junior dasturchi "har so'rovga yangi ulanish" qilib, serverni behuda bo'g'adi. Ulanish — qimmat resurs, uni asrash kerak.

### 📝 O'zingizni sinang

**Test**

1. TCP three-way handshake qanday tartibda bo'ladi?
   A) ACK → SYN → SYN-ACK
   B) SYN → SYN-ACK → ACK
   C) SYN → ACK → SYN
   D) Handshake yo'q, ma'lumot to'g'ridan-to'g'ri ketadi

2. TCP quyidagilardan qaysi birini kafolatlamaydi?
   A) Yetkazish (yo'qolgan paket qayta yuboriladi)
   B) Tartib (baytlar yuborilgan tartibda keladi)
   C) Eng past kechikish (minimal latency)
   D) Xatolarni aniqlash

3. Sequence number nima uchun kerak?
   A) Portni aniqlash uchun
   B) Baytlarni raqamlab, qaysi biri yetdi/yo'qoldi/tartibsizligini kuzatish uchun
   C) IP manzilni topish uchun
   D) Shifrlash uchun

4. Nega har so'rovga yangi TCP ulanish ochish qimmat?
   A) Ko'p RAM yeydi
   B) Har ulanish handshake (kamida bir round-trip) va yopish talab qiladi
   C) Portlar tugab qoladi
   D) Yuqoridagilarning bir nechtasi to'g'ri

5. Congestion control nima qiladi?
   A) Ma'lumotni shifrlaydi
   B) Paketlar yo'qola boshlasa yuborish tezligini kamaytiradi
   C) Portni ochadi
   D) DNS so'rovni tezlashtiradi

**Amaliy topshiriq**

1. `tcpdump -i lo -n 'port 9000'` ni ishga tushiring va `tcp_client.go`'ni chaqiring. `[S]`, `[S.]`, `[.]` flaglarini toping. Ulanish yopilganda `[F]` (FIN) flaglarini ham ko'rasizmi?
2. `tcp_client.go`'ni o'zgartiring: bitta ulanish ochib, ustidan `for` sikl bilan 5 ta xabar ketma-ket yuboring va har biriga javob oling. E'tibor bering — handshake atigi bir marta bo'ldi, 5 marta emas. Bu — ulanishni qayta ishlatishning kuchi.
3. Serverni to'xtatib, keyin `tcp_client.go`'ni ishga tushiring. Qanday xato chiqdi? "Connection refused" nimani anglatadi — server yo'q portga SYN yuborilsa nima qaytadi?

**Mulohaza savollari**

1. TCP "ishonchli oqim" illyuziyasini beradi, lekin ostida paketlar, sequence numberlar, qayta yuborishlar bor. Bu abstraksiya dasturchiga qanday yengillik beradi? Uning "narxi" nima?
2. Faylni yuklab olayotganda internet uzilib-ulanib turdi, lekin fayl baribir buzilmasdan to'liq yuklandi. TCP'ning qaysi xususiyatlari bunga sabab?
3. Nega TCP handshake aynan uch qadam? Ikki qadam yetarli bo'lmasmidi? (Maslahat: har ikki tomon ham bir-birini eshitayotganiga ishonch hosil qilishi kerak.)

---

## 2.3 UDP: tezkor kuryer

Endi teskari falsafani ko'ramiz. Buyurtma xat o'rniga oddiy otkritka jo'natasiz: tashladingiz — ketdi. Yetib bordimi, tartib bilan keldimi — hech kim kafolat bermaydi. Lekin **tez** va **arzon**. Bu — **UDP** (User Datagram Protocol).

UDP — TCP'ning aksi. U handshake qilmaydi, ulanish o'rnatmaydi, yo'qolgan paketni qayta yubormaydi, tartibni kafolatlamaydi. U shunchaki ma'lumotni **datagram** deb atalgan mustaqil bo'lakka joylab, simga otadi — "yetsa yetdi". Xuddi tezkor kuryer eshik oldiga paketni tashlab, tasdiq kutmasdan ketib qolgani kabi.

> UDP — ishonchsiz (best-effort), ulanishsiz (connectionless) transport protokoli. Handshake yo'q, kafolat yo'q, tartib yo'q — faqat tezlik va soddalik.

"Ishonchsiz" so'zi qo'rqinchli eshitiladi, lekin bu kamchilik emas — bu **tanlov**. Ba'zi ma'lumotlar uchun ishonchlilik keraksiz, hatto zararli:

- **Video/audio qo'ng'iroq** — bitta kadr yo'qolsa, uni qayta so'rashning ma'nosi yo'q; u kadr allaqachon o'tib ketgan. Kutgandan ko'ra, yo'qolganini unutib, keyingisini olgan yaxshi. Uzilgan ovozdan ko'ra bir zumlik "sakrash" afzal.
- **Onlayn o'yinlar** — o'yinchining eski joylashuvini qayta yuborishning foydasi yo'q; yangisi kerak.
- **DNS so'rovlari** — bitta kichik so'rov-javob uchun butun TCP handshake ortiqcha. DNS aynan shu sabab UDP ishlatadi (esingizdami, 1.3).
- **Kuryer joylashuvi** — TezYetkaz muammosining javobi! Eski koordinata keraksiz, yangisi 1 sekunddan keyin baribir keladi.

UDP echo serverini yozamiz:

```go
// udp_server.go — UDP server
package main

import (
	"fmt"
	"net"
)

func main() {
	// UDP manzil
	addr, _ := net.ResolveUDPAddr("udp", ":9001")
	conn, err := net.ListenUDP("udp", addr)
	if err != nil {
		fmt.Println("Xato:", err)
		return
	}
	defer conn.Close()
	fmt.Println("UDP server :9001 da...")

	bufer := make([]byte, 1024)
	for {
		// Datagram va uni yuborgan manzilni o'qiymiz
		// DIQQAT: "Accept" yo'q! Ulanish tushunchasi yo'q.
		n, clientAddr, err := conn.ReadFromUDP(bufer)
		if err != nil {
			continue
		}
		matn := string(bufer[:n])
		fmt.Printf("%s dan: %s\n", clientAddr, matn)

		// Javobni o'sha manzilga otamiz
		javob := fmt.Sprintf("Qabul qilindi: %s", matn)
		conn.WriteToUDP([]byte(javob), clientAddr)
	}
}
```

E'tibor bering — TCP serverdagi `Accept()` va `go handle(conn)` bu yerda **yo'q**. UDP'da "ulanish" tushunchasi yo'q, shuning uchun ochiladigan-yopiladigan ulanish ham yo'q. Bitta socket barcha clientlardan datagram qabul qiladi, har birining manzilini `ReadFromUDP` qaytaradi.

Ishga tushiring:

```bash
go run udp_server.go
```

`nc`'ning UDP rejimida (`-u`) sinang:

```bash
nc -u localhost 9001
```

```
Salom UDP
Qabul qilindi: Salom UDP
```

Tashqaridan bir xil ko'rinadi, lekin ichida katta farq bor. Buni `tcpdump` bilan tasdiqlang:

```bash
sudo tcpdump -i lo -n 'udp port 9001'
```

Xabar yuborganingizda faqat **ikkita** qator ko'rasiz — bitta datagram ketdi, bitta qaytdi. Handshake yo'q! TCP'dagi `[S]`, `[S.]`, `[.]` uch qadamni eslang — UDP'da ular umuman yo'q. Aynan shu — UDP'ning tezligi.

> **🔧 Kapot ostida**
>
> UDP datagramining boshida (header) atigi 8 bayt bor: manba port, manzil port, uzunlik, checksum. Tamom. Solishtiring: TCP header'i kamida 20 bayt va sequence number, ACK number, window size, flaglar kabi ko'p maydonni saqlaydi. UDP shunchalik yengil. Lekin nozik jihat bor: **UDP datagrami bo'linmaydi (odatda)**. Agar datagram tarmoq MTU'sidan (~1500 bayt) katta bo'lsa, u IP qatlamida bo'laklarga bo'linadi (fragmentation) va agar bitta bo'lak yo'qolsa, **butun datagram yo'qoladi** — TCP kabi faqat yo'qolganini qayta so'ray olmaysiz. Shuning uchun UDP dasturlarida datagram hajmini kichik (odatda ~512 yoki MTU'dan kichik) tutish tavsiya etiladi. Yana bir tuzoq: UDP'da oqim boshqaruvi yo'q — tez yuborsangiz, qabul qiluvchining buferi to'lib toshib, datagramlar shovqinsiz yo'qolaveradi.

TCP va UDP'ni yonma-yon qo'yamiz:

| Xususiyat | TCP | UDP |
|-----------|-----|-----|
| Ulanish | Bor (handshake) | Yo'q |
| Yetkazish kafolati | Ha | Yo'q |
| Tartib kafolati | Ha | Yo'q |
| Tezlik | Sekinroq | Tezroq |
| Header hajmi | 20+ bayt | 8 bayt |
| Oqim/congestion control | Bor | Yo'q |
| Qachon | Veb, fayl, email, DB | Video, o'yin, DNS, joylashuv |

Eng muhim xulosa: **TCP yoki UDP — bu "qaysi biri yaxshiroq" savoli emas, "vazifaga qaysi biri mos" savoli.** Yaxshi muhandis har vazifaga to'g'ri asbob tanlaydi.

> **⚠️ Amaliyotda**
>
> "UDP tez, hammasini UDP qilaman" degan qaror — falokat. Fayl yuklashni UDP'da qilsangiz, bir bayt yo'qolsa fayl buziladi va siz TCP'ning butun ishonchlilik mexanizmini o'zingiz qaytadan yozishga majbur bo'lasiz — bu esa "velosipedni qaytadan ixtiro qilish", ko'pincha xatolar bilan. Aksincha, kuryer joylashuvini TCP'da qilsangiz — modul boshidagi TezYetkaz muammosi. Qoida: **ishonchlilik shart bo'lsa TCP, tezlik muhim va yo'qotish kechirimli bo'lsa UDP.** Agar UDP ustida biroz ishonchlilik kerak bo'lsa (masalan, o'yin holati), kerakli qismini o'zingiz qo'shasiz — bu aynan QUIC qilgan ish (2.5).

### 📝 O'zingizni sinang

**Test**

1. UDP quyidagilardan qaysi birini QILADI?
   A) Three-way handshake
   B) Yo'qolgan paketni qayta yuborish
   C) Ma'lumotni datagram sifatida tez yuborish
   D) Tartibni kafolatlash

2. Nega DNS so'rovlari odatda UDP ishlatadi?
   A) DNS shifrlangan
   B) Kichik so'rov-javob uchun TCP handshake ortiqcha xarajat
   C) UDP ishonchliroq
   D) DNS faqat UDP'ni qo'llab-quvvatlaydi

3. Video qo'ng'iroqda bitta kadr yo'qolsa, nega uni qayta so'rash mantiqsiz?
   A) Qayta so'rash mumkin emas
   B) U kadr allaqachon o'tib ketgan; kutgandan yangi kadr yaxshi
   C) Video TCP ishlatadi
   D) Kadrlar hech qachon yo'qolmaydi

4. UDP header'i TCP'ga nisbatan qanchalik yengil?
   A) Bir xil hajm
   B) UDP ~8 bayt, TCP ~20+ bayt
   C) UDP kattaroq
   D) UDP header'i yo'q

5. UDP kodida nega `Accept()` yo'q?
   A) Xato, bo'lishi kerak edi
   B) UDP'da ulanish tushunchasi yo'q, shuning uchun ochiladigan ulanish ham yo'q
   C) Go UDP'ni qo'llab-quvvatlamaydi
   D) `Accept` faqat serverda kerak

**Amaliy topshiriq**

1. Kuryer joylashuvini yuboruvchi UDP client yozing (`udp_client.go`): u har 1 sekundda serverga tasodifiy koordinata (`fmt.Sprintf("lat=%.4f,lon=%.4f", ...)`) yuborsin, 10 marta. Serverda ular ko'rinishini kuzating. Bu — TezYetkaz'ning kuryer kuzatuvining to'g'ri yechimi.
2. `tcpdump` bilan bir xil xabarni bir marta TCP echo serverga (`nc localhost 9000`), bir marta UDP echo serverga (`nc -u localhost 9001`) yuboring. Har biri necha paket ketkazdi? Farqni yozib oling.
3. UDP serverni **to'xtatib**, keyin unga `nc -u localhost 9001` bilan xabar yuboring. Nima bo'ldi? (Diqqat: TCP'dan farqli, "connection refused" darhol chiqmasligi mumkin — nega, deb o'ylab ko'ring.)

**Mulohaza savollari**

1. "Ishonchsizlik" UDP'ning kamchiligi emas, balki maqsadli tanlovi ekanini o'z so'zlaringiz bilan tushuntiring. Qaysi ilovalar uchun ishonchlilik aslida zararli?
2. UDP ustida biroz ishonchlilik qurmoqchisiz (masalan, "muhim xabarlar yetganini tasdiqlash"). Buni qanday qilardingiz? (Sizning javobingiz — QUIC/HTTP3 ixtirosiga yaqin.)
3. TezYetkaz'da qaysi ma'lumot TCP, qaysi biri UDP orqali yuborilishi kerak? Buyurtma to'lovi, kuryer joylashuvi, chat xabarlari, restoran menyusi — har birini tasniflang va sababini ayting.

---

## 2.4 Network Layer va NAT: paketlar dunyoni qanday kezadi

Hozirgacha "ma'lumot serverga yetib boradi" dedik — lekin qanday? Transport qatlami (TCP/UDP) segment/datagram yasaydi, lekin ularni **manzilga eltish** — bir pog'ona pastdagi **Network qatlami**ning, ya'ni **IP** (Internet Protocol)ning ishi. Agar TCP — buyurtma xatning mazmuni bo'lsa, IP — konvertdagi manzil va pochta tarmog'i.

IP butun ishning "manzillash va yo'naltirish" qismini bajaradi. Har bir paketga **manba IP** va **manzil IP** yoziladi, va paket **router**lar (yo'naltiruvchilar) zanjiri orqali, sakrab-sakrab (hop-by-hop) manziliga yetkaziladi. Hech bir router butun yo'lni bilmaydi — har biri faqat "keyingi qadam qayerga" ekanini biladi. Toshkentdan Amerikaga xat ketayotganda, har bir pochta bo'limi faqat "buni keyingi qaysi shaharga jo'natsam yaqinlashadi" deb biladi, xolos.

Buni o'z ko'zingiz bilan ko'rish uchun `traceroute` bor — u paketingiz qaysi routerlardan o'tishini ko'rsatadi:

```bash
traceroute example.com
```

```
 1  192.168.1.1  (router uyingizdagi)      1 ms
 2  10.20.30.1   (provayder)               5 ms
 3  84.54.xx.xx  (provayder magistrali)   12 ms
 4  ...          (xalqaro kanal)          80 ms
 ...
12  93.184.216.34 (example.com)          200 ms
```

Har bir qator — bitta "sakrash" (hop), bitta router. Paketingiz shu zanjir orqali dunyoni kezib manziliga yetadi. Kechikish (ms) har qadamda ortib borishiga e'tibor bering.

Endi eng chalkash, lekin kundalik hayotimizga eng ta'sirli tushuncha — **NAT** (Network Address Translation). Muammo shundan boshlanadi: IPv4 manzillari (masalan, `185.74.5.10`) atigi ~4 milliard dona, va ular allaqachon tugagan. Dunyoda esa milliardlab qurilma bor. Qanday qilib har bir telefon, kompyuter, muzlatgichga IP yetadi?

Javob — **NAT**. Uyingizdagi barcha qurilmalar (telefon, noutbuk, TV) bitta **umumiy (public) IP** ortida yashiringan **xususiy (private) IP**larni ishlatadi. Sizning telefoningiz `192.168.1.5`, noutbukingiz `192.168.1.6` — bular xususiy manzillar, faqat uyingiz ichida ma'noli. Internetga chiqqanda esa router hammasini o'zining bitta public IP'siga "tarjima" qiladi.

> NAT — bir nechta xususiy IP manzilni bitta umumiy IP manzil ortiga yashiruvchi mexanizm. Router chiqadigan paketlarning manba IP/portini o'zgartirib, jadval yuritadi va javob kelganda uni to'g'ri ichki qurilmaga qaytaradi.

Buni o'zingizda ko'ring. Terminaldan xususiy IP'ingizni toping:

```bash
ip addr | grep "inet "
# yoki: hostname -I
```

Odatda `192.168.x.x` yoki `10.x.x.x` chiqadi — bu xususiy IP. Endi internet sizni qaysi IP bilan ko'rishini toping:

```bash
curl https://api.ipify.org
```

Butunlay boshqa manzil chiqadi — bu router'ingizning public IP'si. Uy tarmog'idagi hamma qurilma internetga aynan shu bitta IP bilan chiqadi. Mana NAT ishlab turibdi.

> **🔧 Kapot ostida**
>
> NAT qanday qilib qaysi javob qaysi qurilmaga tegishli ekanini biladi? **Port**lar orqali. Telefoningiz `192.168.1.5:51000` dan `example.com:443`ga so'rov yuborganda, router uni `[public_IP]:62000 → example.com:443` ga tarjima qiladi va o'z jadvaliga yozadi: "62000 porti = 192.168.1.5:51000". Javob `[public_IP]:62000`ga qaytganda, router jadvalga qarab, uni to'g'ri telefonga (`192.168.1.5:51000`) yo'naltiradi. Bu **jadval** router xotirasida yashaydi va har bir aktiv ulanish uchun bitta yozuv bor. Shuning uchun juda ko'p bir vaqtli ulanish routerni bo'g'ishi mumkin. NAT'ning katta oqibati: **tashqaridan sizning telefoningizga to'g'ridan-to'g'ri ulanib bo'lmaydi** — jadvalda yozuv yo'q, router "buni kimga bersam?" deb bilolmaydi. Aynan shuning uchun uy kompyuteringizda server ochsangiz, do'stingiz unga tashqaridan kira olmaydi — bu 5-moduldagi **tunneling** muammosining ildizi!

NAT'ning bu "tashqaridan kirib bo'lmaydi" xususiyati ham ne'mat, ham la'nat. Ne'mat — u tabiiy himoya (firewall) vazifasini bajaradi: internetdan kimdir to'g'ridan-to'g'ri telefoningizga hujum qila olmaydi. La'nat — peer-to-peer aloqa (masalan, ikki uy kompyuteri o'rtasida to'g'ridan-to'g'ri ulanish, o'yin, tunnel) qiyinlashadi. Bu muammoni yechish uchun STUN, TURN, hole punching kabi hiyla-nayranglar o'ylab topilgan (5-modulda tegib o'tamiz).

Va nihoyat, **IPv6**. IPv4 manzillari tugagach, insoniyat yangi versiya yaratdi — IPv6, `2001:0db8::1` ko'rinishida, 128 bit. Uning manzillari shunchalik ko'pki (~340 undecillion), har bir qum donasiga alohida IP bersa ham tugamaydi. IPv6'da har bir qurilmaga haqiqiy public IP berish mumkin, ya'ni NAT nazariy jihatdan keraksiz. Lekin dunyo hali to'liq IPv6'ga o'tmagan — o'tish o'nlab yillarga cho'zilyapti, shuning uchun ikkalasi yonma-yon yashaydi.

### 📝 O'zingizni sinang

**Test**

1. Network qatlami (IP) asosan nima qiladi?
   A) Ulanishni ishonchli qiladi
   B) Paketlarni manba'dan manzilga, routerlar orqali yo'naltiradi
   C) Ma'lumotni shifrlaydi
   D) Portlarni ochadi

2. `traceroute` nimani ko'rsatadi?
   A) DNS yozuvlarini
   B) Paket o'tadigan routerlar (hops) zanjirini
   C) Ochiq portlarni
   D) TLS sertifikatni

3. NAT nima muammoni hal qiladi?
   A) DNS sekinligini
   B) IPv4 manzillari yetishmasligini — ko'p qurilmani bitta public IP ortida yashiradi
   C) Paketlarning yo'qolishini
   D) TLS shifrlashni

4. Nima uchun uy kompyuteringizdagi serverga do'stingiz tashqaridan to'g'ridan-to'g'ri ulana olmaydi?
   A) Server yomon yozilgan
   B) NAT jadvalida tashqaridan kelgan ulanish uchun yozuv yo'q
   C) IPv6 yoqilmagan
   D) DNS ishlamayapti

5. `192.168.1.5` va `10.0.0.3` — bular qanday manzillar?
   A) Public (umumiy) IP
   B) Private (xususiy) IP — faqat lokal tarmoqda ma'noli
   C) IPv6 manzillar
   D) DNS server manzillari

6. IPv6 nima uchun yaratildi?
   A) Tezroq bo'lgani uchun
   B) IPv4 manzillari tugab qolgani uchun (128 bit — deyarli cheksiz manzil)
   C) Xavfsizroq bo'lgani uchun
   D) NAT'ni majburiy qilish uchun

**Amaliy topshiriq**

1. O'zingizning xususiy IP'ingizni (`hostname -I`) va public IP'ingizni (`curl https://api.ipify.org`) topib, solishtiring. Ular nega har xil? Uydagi boshqa qurilmadan ham public IP'ni tekshiring — bir xilmi?
2. `traceroute` (yoki Windowsda `tracert`) bilan `example.com` va biror o'zbek saytiga (`kun.uz`) yo'lni ko'ring. Qaysi biri kamroq hop va kamroq kechikish oldi? Nega — geografiya haqida o'ylang.
3. Xususiy IP diapazonlarini qidiring: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Nega aynan shu diapazonlar "xususiy" deb ajratilgan? Sizning uy tarmog'ingiz qaysi diapazonda?

**Mulohaza savollari**

1. NAT ham himoya, ham to'siq. Uning "tashqaridan kirib bo'lmaydi" xususiyati qaysi holatda foyda, qaysi holatda muammo?
2. Agar dunyo ertaga to'liq IPv6'ga o'tsa, NAT keraksiz bo'lib qoladimi? Bu yaxshimi yoki NAT'ning himoya foydasi yo'qoladimi?
3. Router "keyingi qadam qayerga" ekanini qanday biladi deb o'ylaysiz? (Bu — routing jadvallari va BGP mavzusi; qidirib, umumiy tasavvur hosil qiling.)

---

## 2.5 HTTP/3 va QUIC: eski muammoga yangi javob

Endi qiziq bir joyga keldik. Yuqorida TCP ishonchli, lekin sekinroq (handshake, congestion control) dedik. UDP tez, lekin kafolatsiz dedik. Xo'sh, ikkalasining eng yaxshi tomonini birlashtirib bo'lmaydimi — UDP tezligida, TCP ishonchliligida? Aynan shu savolga javob — **QUIC** va uning ustida qurilgan **HTTP/3**.

Avval muammoni tushunaylik. HTTP/1.1 va HTTP/2 TCP ustida ishlaydi. TCP'ning bitta nozik kamchiligi bor — **head-of-line blocking** (navbat boshining tiqilishi). TCP baytlarni **qat'iy tartibda** yetkazadi. Agar bitta paket yo'qolsa, TCP undan keyingi hamma paketni — garchi ular allaqachon yetib kelgan bo'lsa ham — **ushlab turadi**, yo'qolgani qayta kelguncha. Bir mashina buzilib qolsa, orqasidagi butun kolonna to'xtab qolgani kabi.

HTTP/2 bitta TCP ulanishi ustidan ko'p so'rovni parallel yuborishga (multiplexing) urindi, lekin TCP'ning shu kamchiligi tufayli bitta paket yo'qolsa, **hamma** parallel so'rov to'xtab qolardi. Muammo HTTP'da emas, uning ostidagi TCP'da edi.

> QUIC — TCP o'rniga **UDP ustida** qurilgan yangi transport protokoli. U TCP'ning ishonchlilik, tartib, congestion control mexanizmlarini o'zida qaytadan, lekin **har bir oqim (stream) uchun alohida** amalga oshiradi — shuning uchun bitta stream'dagi yo'qotish boshqalarni to'xtatmaydi. HTTP/3 — HTTP'ning QUIC ustida ishlaydigan versiyasi.

QUIC'ning ustunliklari:

**1. Head-of-line blocking yo'q.** QUIC'da har bir stream mustaqil. Bitta rasm yuklanayotganda paket yo'qolsa, boshqa rasm va matn bemalol yuklanaveradi. TCP'da bu mumkin emas edi.

**2. Tezroq ulanish.** TCP+TLS ulanishi kamida 2-3 round-trip oladi (TCP handshake + TLS handshake). QUIC ularni **birlashtiradi** — ulanish va shifrlash bir vaqtda o'rnatiladi, ko'pincha **1 round-trip**da, hatto avval ulangan serverga **0 round-trip** (0-RTT)da. Modul boshidagi TezYetkaz kechikish muammosiga aynan shunday yechim.

**3. Connection migration.** Telefoningiz Wi-Fi'dan mobil internetga o'tsa, TCP ulanishi uziladi (IP o'zgardi, connection to'rtligi buzildi — 2.1'ni eslang). QUIC esa ulanishni IP'ga emas, o'z **connection ID**'siga bog'laydi, shuning uchun tarmoq o'zgarganda ham ulanish uzilmaydi — video ko'rib turgan payt Wi-Fi'dan chiqib ketsangiz ham, uzilmasdan davom etadi.

Go'da QUIC/HTTP3 standart kutubxonada yo'q, lekin `quic-go` kutubxonasi bor. Ma'lumot uchun oddiy misol (real ishlatishda TLS sertifikat kerak):

```go
// http3 mijozi (quic-go/http3 paketi bilan)
// go get github.com/quic-go/quic-go/http3
package main

import (
	"fmt"
	"io"
	"net/http"

	"github.com/quic-go/quic-go/http3"
)

func main() {
	// Transport'ni HTTP/3 (QUIC) ga o'zgartiramiz
	client := &http.Client{
		Transport: &http3.Transport{},
	}

	resp, err := client.Get("https://www.google.com")
	if err != nil {
		fmt.Println("Xato:", err)
		return
	}
	defer resp.Body.Close()

	fmt.Println("Protokol:", resp.Proto) // HTTP/3.0
	body, _ := io.ReadAll(resp.Body)
	fmt.Printf("Javob hajmi: %d bayt\n", len(body))
}
```

Kutilgan natija (Google HTTP/3'ni qo'llab-quvvatlaydi):

```
Protokol: HTTP/3.0
Javob hajmi: 15234 bayt
```

`resp.Proto` da `HTTP/3.0` chiqishi — so'rovingiz UDP ustidagi QUIC orqali ketganini bildiradi. Brauzeringizda ham buni ko'rish mumkin: DevTools → Network → "Protocol" ustunida `h3` ko'rinsa, sayt HTTP/3 ishlatyapti (Google, YouTube, Cloudflare saytlari — deyarli hammasi).

> **🔧 Kapot ostida**
>
> QUIC UDP ustida qurilgani ajablanarli — axir UDP "ishonchsiz" edi-ku? Gap shundaki, QUIC UDP'ni faqat "yengil yetkazuvchi truba" sifatida ishlatadi, ishonchlilikni esa **o'zi**, foydalanuvchi maydonida (user space) quradi. Nega TCP kabi kernel'da emas? Chunki TCP operatsion tizim yadrosiga (kernel) chuqur singib ketgan — uni yangilash uchun butun OS'ni yangilash kerak, bu esa o'n yillar oladi. QUIC esa oddiy dastur kutubxonasi — brauzer yoki server o'zi bilan olib yuradi, xohlagancha yangilaydi. Yana bir nozik jihat: QUIC'da **shifrlash majburiy va ichiga qurilgan** (TLS 1.3 QUIC'ning ajralmas qismi). TCP'da TLS alohida qatlam edi; QUIC'da u bir butun. Shuning uchun QUIC'da "shifrlanmagan" rejim umuman yo'q — 3-modulda buni chuqur ochamiz.

> **⚠️ Amaliyotda**
>
> HTTP/3 zo'r, lekin "eski hammasini tashlab, HTTP/3'ga o'tamiz" degan qaror xato. Birinchidan, ba'zi korporativ tarmoqlar va firewall'lar UDP trafikni (ayniqsa `443` UDP portida) bloklaydi — chunki an'anaviy veb TCP'da edi. Shuning uchun HTTP/3 saytlari doim **fallback** qoldiradi: agar QUIC ishlamasa, TCP'dagi HTTP/2 yoki HTTP/1.1'ga qaytadi. Ikkinchidan, QUIC ishonchlilikni user space'da qilgani uchun ba'zan TCP'ga qaraganda **ko'proq CPU** yeydi (kernel optimizatsiyalaridan foydalanolmaydi). Juda yuqori yuklamada bu sezilishi mumkin. Xulosa: HTTP/3'ni qo'shing, lekin TCP fallback'ni doim saqlang — bu ikkisi raqib emas, sherik.

### 📝 O'zingizni sinang

**Test**

1. QUIC qaysi transport protokoli ustida qurilgan?
   A) TCP
   B) UDP
   C) Yangi, mustaqil protokol
   D) IP to'g'ridan-to'g'ri

2. TCP'dagi "head-of-line blocking" nima?
   A) Server ishdan chiqishi
   B) Bitta paket yo'qolsa, undan keyingilari (yetib kelgan bo'lsa ham) ushlab turilishi
   C) DNS sekinligi
   D) NAT muammosi

3. QUIC head-of-line blocking'ni qanday hal qiladi?
   A) Paketlarni shifrlab
   B) Har oqim (stream) uchun ishonchlilikni alohida boshqarib — bir stream yo'qotishi boshqalarni to'xtatmaydi
   C) TCP'ni tezlashtirib
   D) UDP'ni o'chirib

4. "Connection migration" nima foyda beradi?
   A) Serverni ko'chirish
   B) Wi-Fi'dan mobil internetga o'tganda ulanish uzilmasligi
   C) DNS'ni tezlashtirish
   D) Portni o'zgartirish

5. Nega QUIC ishonchlilikni kernel'da emas, user space'da quradi?
   A) User space tezroq
   B) TCP kernel'ga singib ketgan va uni yangilash o'n yillar oladi; user space kutubxonani istagancha yangilash mumkin
   C) Kernel UDP'ni qo'llamaydi
   D) Xavfsizlik uchun

**Amaliy topshiriq**

1. Brauzeringizda DevTools (F12) → Network oching, `google.com` yoki `youtube.com`ga kiring. "Protocol" ustunini yoqing (ustun sarlavhasiga o'ng tugma). `h3` (HTTP/3) ko'rinadigan so'rovlarni toping. Qaysi resurslar h3, qaysilari h2?
2. `curl --http3 https://www.google.com -v` bajaring (curl'ning yangi versiyasi kerak). Handshake TCP'dagidan nimasi bilan farq qildi? (Agar curl'ingiz `--http3`ni qo'llamasa, buni qayd eting — bu ham fallback muammosining bir ko'rinishi.)
3. `quic-go/http3` bilan yuqoridagi mijoz kodini ishlatib ko'ring. `resp.Proto`da nima chiqdi? Endi oddiy `http.Get` bilan xuddi shu saytga kiring va `resp.Proto`ni solishtiring.

**Mulohaza savollari**

1. QUIC "UDP tezligi + TCP ishonchliligi" deymiz. Lekin ishonchlilik tekin emas — QUIC uni qaytadan yozishi kerak bo'ldi. Bu qanday narx (murakkablik, CPU) evaziga keldi?
2. Nega HTTP/3 saytlari doim TCP fallback qoldiradi? Bu 2.3'dagi "to'g'ri asbob tanlash" falsafasiga qanday bog'lanadi?
3. QUIC ishonchlilikni UDP ustida qaytadan qurdi. Bu 2.3'ning "UDP ustida biroz ishonchlilik kerak bo'lsa, o'zingiz qo'shasiz" gapining aynan amaliyotidir. Sizningcha, TezYetkaz kuryer kuzatuvi uchun oddiy UDP yetarlimi yoki QUIC-simon narsa kerakmi?

---

## 2.6 0dan HTTP server quramiz

Vaqti keldi. Butun modul davomida yig'ilgan bilim — socket, TCP, HTTP tili — hammasini bir joyga jamlaymiz. 1-modulda `http.ListenAndServe` sehr edi. Endi biz o'sha sehrni **o'zimiz**, faqat `net` paketi (xom TCP socket) ustida qayta yozamiz. HTTP — bu, esingizda bo'lsa, shunchaki TCP ustidan yuboriladigan matn. Demak, biz shu matnni o'qib, tushunib, javob matnini yozsak — bizda HTTP server bo'ladi.

HTTP so'rovining tuzilishini eslang (1.2'dagi `curl -v`):

```
GET /restoranlar HTTP/1.1\r\n     ← so'rov qatori
Host: localhost:8080\r\n          ← header
User-Agent: curl/8.5.0\r\n        ← header
\r\n                              ← bo'sh qator (header tugadi)
[body — GET'da odatda bo'sh]
```

Diqqat: har qator `\r\n` (carriage return + line feed) bilan tugaydi, header'lar bo'sh qator (`\r\n`) bilan yakunlanadi. Bu — HTTP'ning aniq qoidasi. Javob ham xuddi shunday tuzilgan:

```
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Content-Length: 5\r\n
\r\n
Salom
```

Demak, bizning vazifa: TCP socketdan kelgan matnni shu qoida bo'yicha o'qish (parse), so'rovni tushunish, va shu qoida bo'yicha javob matnini yozish. Boshladik:

```go
// mini_http.go — 0dan HTTP server, faqat net paketi ustida
package main

import (
	"bufio"
	"fmt"
	"net"
	"strings"
)

func main() {
	// 1. Xom TCP socket ochamiz (net/http EMAS!)
	listener, err := net.Listen("tcp", ":8080")
	if err != nil {
		panic(err)
	}
	defer listener.Close()
	fmt.Println("Mini HTTP server :8080 da (net paketi ustida)...")

	for {
		conn, err := listener.Accept()
		if err != nil {
			continue
		}
		go handleHTTP(conn) // har ulanishni alohida goroutine'da
	}
}

func handleHTTP(conn net.Conn) {
	defer conn.Close()
	reader := bufio.NewReader(conn)

	// --- 2. So'rov qatorini o'qiymiz: "GET /path HTTP/1.1" ---
	soravQatori, err := reader.ReadString('\n')
	if err != nil {
		return
	}
	soravQatori = strings.TrimSpace(soravQatori)
	qismlar := strings.Fields(soravQatori) // ["GET", "/path", "HTTP/1.1"]
	if len(qismlar) < 3 {
		yozJavob(conn, 400, "text/plain", "Bad Request")
		return
	}
	metod, yol := qismlar[0], qismlar[1]
	fmt.Printf("So'rov: %s %s\n", metod, yol)

	// --- 3. Header'larni bo'sh qatorgacha o'qiymiz ---
	headerlar := make(map[string]string)
	for {
		qator, err := reader.ReadString('\n')
		if err != nil {
			return
		}
		qator = strings.TrimSpace(qator)
		if qator == "" { // bo'sh qator = header tugadi
			break
		}
		if idx := strings.Index(qator, ":"); idx != -1 {
			kalit := strings.TrimSpace(qator[:idx])
			qiymat := strings.TrimSpace(qator[idx+1:])
			headerlar[kalit] = qiymat
		}
	}

	// --- 4. Marshrutlash (routing) — o'zimiz yozamiz ---
	switch {
	case metod == "GET" && yol == "/":
		yozJavob(conn, 200, "text/plain; charset=utf-8", "Salom! Bu 0dan qurilgan server.")
	case metod == "GET" && yol == "/restoranlar":
		json := `[{"id":1,"nomi":"Milliy Taomlar"},{"id":2,"nomi":"Osh Markazi"}]`
		yozJavob(conn, 200, "application/json; charset=utf-8", json)
	case metod == "GET" && yol == "/host":
		yozJavob(conn, 200, "text/plain", "Sen so'ragan Host: "+headerlar["Host"])
	default:
		yozJavob(conn, 404, "text/plain; charset=utf-8", "Topilmadi: "+yol)
	}
}

// --- 5. HTTP javobini QO'LDA yozamiz ---
func yozJavob(conn net.Conn, status int, contentType, body string) {
	matnlar := map[int]string{200: "OK", 400: "Bad Request", 404: "Not Found"}

	// Javob qatori + header'lar + bo'sh qator + body
	fmt.Fprintf(conn, "HTTP/1.1 %d %s\r\n", status, matnlar[status])
	fmt.Fprintf(conn, "Content-Type: %s\r\n", contentType)
	fmt.Fprintf(conn, "Content-Length: %d\r\n", len(body))
	fmt.Fprintf(conn, "Connection: close\r\n")
	fmt.Fprintf(conn, "\r\n") // header tugadi
	fmt.Fprint(conn, body)    // body
}
```

Ishga tushiring:

```bash
go run mini_http.go
```

Endi eng zavqli qismi — buni **brauzer** ham, `curl` ham oddiy HTTP server deb qabul qiladi, chunki biz HTTP qoidalariga to'liq amal qildik:

```bash
curl -v http://localhost:8080/restoranlar
```

```
> GET /restoranlar HTTP/1.1
> Host: localhost:8080
>
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< Content-Length: 62
< Connection: close
<
[{"id":1,"nomi":"Milliy Taomlar"},{"id":2,"nomi":"Osh Markazi"}]
```

Brauzeringizdan ham `http://localhost:8080/restoranlar` ochib ko'ring — JSON ko'rinadi. `http://localhost:8080/host` ochsangiz, brauzer avtomatik yuborgan `Host` header'ini qaytaradi. Yo'q sahifa so'rasangiz — `404`.

**Mana shu — `http.ListenAndServe` ichida sodir bo'ladigan narsaning aynan o'zi.** Go'ning standart `net/http` paketi, albatta, ancha murakkab (keep-alive, chunked encoding, HTTP/2, xavfsizlik, ming xil chekka holat), lekin uning **yuragi** — aynan siz hozir yozgan narsa: TCP'dan matn o'qi, parse qil, javob matnini yoz. Sehr yo'q, faqat qoida va matn.

> **🔧 Kapot ostida**
>
> `Connection: close` header'ini qo'shdik — bu server har javobdan keyin TCP ulanishni yopishini bildiradi. Haqiqiy `net/http` esa `Connection: keep-alive` ishlatadi: bir TCP ulanish ustidan **ko'p** HTTP so'rov-javob yuboradi, ulanishni ochiq qoldiradi. Bu — 2.2'da gaplashgan "ulanishni qayta ishlatish" optimizatsiyasi. Buni to'g'ri qilish uchun serverimiz har javobdan keyin yangi so'rovni **o'sha** ulanishdan o'qishga tayyor turishi, va `Content-Length`ga qarab qayerda bir so'rov tugab, ikkinchisi boshlanishini aniq bilishi kerak edi. Aynan shu sabab `Content-Length` shunchalik muhim (1.2'ni eslang) — keep-alive'da ulanishda so'rovlar ketma-ket oqadi, va ularni bir-biridan ajratishning yagona yo'li — har birining aniq uzunligini bilish. Bizning oddiy serverimiz buni qo'llamaydi (`close` qilib qo'ya qoldik), lekin endi nega kerakligini bilasiz.

> **⚠️ Amaliyotda**
>
> Bizning parser sodda — u "yaxshi niyatli" client'ni kutadi. Haqiqiy dunyoda esa yovuz client jo'natadi: cheksiz uzun header (xotirani to'ldirish uchun), `\r\n` o'rniga faqat `\n`, `Content-Length`da yolg'on raqam, so'rovni yarmida yuborib to'xtash (Slowloris hujumi — 3-modul). Sizning `reader.ReadString('\n')` cheksiz kutishi mumkin — bu DoS eshigi. Ishlab chiqarish serverida **doim timeout** (`conn.SetReadDeadline`), **header hajmi chegarasi**, va **body hajmi chegarasi** bo'lishi shart. Aynan shu son-sanoqsiz chekka holatni to'g'ri hal qilgani uchun `net/http`ni ishlatamiz — o'zimiz yozgan mini-server o'rganish uchun ajoyib, lekin ishlab chiqarishga tayyor emas. Kapotni bilish — uni har safar qayta ixtiro qilish degani emas.

### 📝 O'zingizni sinang

**Test**

1. HTTP so'rovida header'lar qayerda tugaydi?
   A) `Content-Length` header'ida
   B) Bo'sh qatorda (`\r\n`)
   C) Fayl oxirida
   D) Birinchi qatordan keyin

2. HTTP so'rov/javob qatorlari qanday belgi bilan tugaydi?
   A) Faqat `\n`
   B) `\r\n` (carriage return + line feed)
   C) Bo'sh joy
   D) Nuqta-vergul

3. Bizning mini-serverimiz `http.ListenAndServe`dan asosan nimasi bilan farq qiladi?
   A) HTTP qoidalariga amal qilmaydi
   B) Yuragi bir xil, lekin keep-alive, timeout, chunked, HTTP/2 va chekka holatlarni qo'llamaydi
   C) Brauzer uni tushunmaydi
   D) TCP ishlatmaydi

4. `Connection: close` va `Connection: keep-alive` orasidagi farq nima?
   A) Shifrlash bor/yo'qligi
   B) `close` — har javobdan keyin ulanish yopiladi; `keep-alive` — bir ulanish ustidan ko'p so'rov
   C) Status kodning farqi
   D) Faqat HTTP/2'da farqi bor

5. Nega bizning oddiy parser DoS hujumiga ochiq?
   A) TCP ishlatgani uchun
   B) Timeout va hajm chegarasi yo'q — yovuz client cheksiz kutdirishi yoki xotirani to'ldirishi mumkin
   C) JSON qaytargani uchun
   D) Goroutine ishlatgani uchun

**Amaliy topshiriq**

1. Mini-serverga `POST /buyurtma` yo'nalishini qo'shing. So'rov body'sini o'qish uchun `Content-Length` header'idan hajmni oling va `reader`dan aynan shuncha bayt o'qing (`io.ReadFull` yordamida). Kelgan body'ni qaytarib bering. Sinang: `curl -X POST -d 'osh,manti' http://localhost:8080/buyurtma`.
2. Serverga `conn.SetReadDeadline(time.Now().Add(5*time.Second))` qo'shing (so'rovni o'qishdan oldin). Endi `nc localhost 8080` bilan ulaning va **hech narsa yozmang**. 5 sekunddan keyin nima bo'ldi? Bu qanday hujumdan himoya qiladi?
3. `telnet localhost 8080` (yoki `nc localhost 8080`) bilan ulanib, HTTP so'rovini **qo'lda** yozing:
   ```
   GET /restoranlar HTTP/1.1
   Host: test
   [Enter, Enter]
   ```
   Server javobini xom holda ko'ring. Bu — HTTP'ning naqadar oddiy matn ekanining eng yaqqol isboti.

**Mulohaza savollari**

1. Mini-serverni yozib, `http.ListenAndServe` haqidagi tasavvuringiz qanday o'zgardi? Endi u sizga "sehr" bo'lib ko'rinadimi?
2. Haqiqiy `net/http` yuzlab chekka holatni hal qiladi (buzuq header, yolg'on `Content-Length`, keep-alive, timeout...). "Kapotni bilish" bilan "har safar o'zing qayta yozish" orasidagi to'g'ri muvozanat qayerda? Qachon xom `net`, qachon `net/http` ishlatasiz?
3. Biz HTTP/1.1 yozdik — sof matn. HTTP/2 va HTTP/3 esa **binar** (ikkilik) format. Nega ular matndan voz kechdi deb o'ylaysiz? (Maslahat: parse tezligi va hajm haqida o'ylang.)

---

## Xulosa

- **Socket** — dastur bilan tarmoq orasidagi rozetka, `IP:port` bilan aniqlanadi. **Connection** to'rtlik (manba IP+port, manzil IP+port) bilan noyob. Server `Listen` → `Accept` qiladi; `Accept` bloklaydi, lekin CPU'siz — kernel navbat yuritib, ulanish kelganda uyg'otadi. Har ulanishni alohida goroutine'da xizmat qilish parallellik beradi.
- **TCP** — ishonchli, tartibli, ulanishga asoslangan. Three-way handshake (SYN → SYN-ACK → ACK), sequence numberlar, qayta yuborish, sliding window, congestion control. Ishonchlilik shart bo'lgan hamma joyda (veb, fayl, DB). Narxi — kechikish va og'irlik.
- **UDP** — yengil, tez, kafolatsiz. Handshake yo'q, tartib yo'q, 8 baytlik header. Video, o'yin, DNS, kuryer joylashuvi — yo'qotish kechirimli, tezlik muhim bo'lgan joyda. "Ishonchsizlik" — kamchilik emas, maqsadli tanlov.
- **IP va NAT** — Network qatlami paketlarni routerlar orqali manzilga yo'naltiradi. NAT ko'p xususiy IP'ni bitta public IP ortida yashiradi (IPv4 tugagani uchun), port jadvali orqali. Oqibati: tashqaridan to'g'ridan-to'g'ri ulanib bo'lmaydi (himoya, lekin P2P/tunnelga to'siq). IPv6 — deyarli cheksiz manzil.
- **QUIC/HTTP3** — UDP ustida qurilgan, ishonchlilikni har stream uchun alohida quradi (head-of-line blocking yo'q), ulanish tezroq (1-RTT/0-RTT), connection migration, majburiy shifrlash. TCP fallback bilan yonma-yon yashaydi.
- **0dan HTTP server** — HTTP shunchaki TCP ustidagi matn: so'rov qatori + header'lar + bo'sh qator + body, hammasi `\r\n` bilan. `http.ListenAndServe`ning yuragi — aynan shu parse-va-javob-yoz sikli. Sehr yo'q, faqat qoida.

## 🏁 Modul yakuniy sinovi

**Test**

1. `net.Listen` chaqirganingizda kernel darajasida nima yaratiladi va nega `Accept()` CPU yemasdan kutadi?
2. TCP three-way handshake'ning uchala qadamini ayting va nega aynan uch qadam kerakligini tushuntiring.
3. Client serveringizga ulanmoqchi, lekin "connection refused" oldi. Bu nimani anglatadi — TCP darajasida nima sodir bo'ldi?
4. Kuryer real-vaqtli joylashuvi uchun TCP yoki UDP? Javobingizni ishonchlilik va tezlik nuqtai nazaridan asoslang.
5. UDP datagrami MTU'dan katta bo'lsa nima bo'ladi, va nega bu TCP'dagidan xavfliroq?
6. NAT qanday qilib qaysi javob qaysi ichki qurilmaga tegishli ekanini biladi? Bunda portlar qanday rol o'ynaydi?
7. Uy kompyuteringizda server ochdingiz, lekin do'stingiz tashqaridan ulana olmayapti. Sabab nima va qaysi modulda buni yechish yo'lini o'rganasiz?
8. TCP'dagi head-of-line blocking nima, va QUIC uni qanday yo'q qiladi?
9. Nega QUIC ishonchlilikni TCP kabi kernel'da emas, user space'da quradi? Bu qanday amaliy foyda beradi?
10. HTTP javobining tuzilishini (qatorlar tartibi va ajratuvchi belgilar) yoddan yozing. Header'lar qayerda tugaydi?
11. `Content-Length` header'i nega, ayniqsa `keep-alive` ulanishda, hayotiy ahamiyatga ega?
12. Bizning 0dan yozgan serverimiz ishlab chiqarishga nega tayyor emas? Kamida uchta yetishmayotgan narsani ayting.

**Mini-loyiha**

1-modulda yozgan TezYetkaz API'sini eslang. Endi uni **ikkita transport ustida** qayta quring:

1. **HTTP qismi (TCP, 0dan):** Ushbu modulning `mini_http.go`'sini kengaytiring. Faqat `net` paketi ustida, `net/http`siz, quyidagi yo'nalishlarni qo'llab-quvvatlansin:
   - `GET /v1/restoranlar` → JSON ro'yxat qaytaradi.
   - `POST /v1/buyurtmalar` → `Content-Length`ga qarab body'ni o'qiydi, `201 Created` qaytaradi.
   - Har so'rovga `conn.SetReadDeadline` bilan 5 sekundlik timeout qo'yilgan bo'lsin (DoS himoyasi).
   - Noto'g'ri so'rov qatoriga `400`, yo'q yo'lga `404`.

2. **Kuryer kuzatuvi (UDP):** Alohida UDP server (`:9001`) yozing — u kuryerlardan `kuryer_id=5;lat=41.31;lon=69.24` ko'rinishidagi datagram qabul qilsin, oxirgi joylashuvni `map`da saqlasin va terminalga chiqarsin. Alohida UDP client 3 ta kuryerni taqlid qilib, har biri har sekundda joylashuv yuborsin.

Tayyor bo'lgach, o'zingizga savol bering: nega buyurtma berish TCP'da, kuryer kuzatuvi UDP'da? Bu tanlovni bir paragrafda yozib qo'ying — bu sizning transport qatlamini haqiqatan tushunganingizning isboti. Keyingi modulda shu HTTP serverni TLS bilan shifrlaymiz, unga hujum qilamiz va himoyalaymiz.
