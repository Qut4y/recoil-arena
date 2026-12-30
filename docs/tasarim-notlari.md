# Recoil Arena: tasarım notları

Mehmet Kutay Tekoğlu. [English](design-notes.md)

## Her yeni fikre altı soru

Tasarım belgemin ikinci bölümünde yazıyorlar. Bir fikir bunlardan birinden geçemezse ya değiştiriyorum ya bırakıyorum.

| Kural | Anlamı | Sorduğum soru |
|---|---|---|
| Ateş = hareket | WASD, ok tuşu, zıplama ve atılma yok. Oyun kolunda çubuklar da yalnızca nişan alır. | Oyuncu ateş etmeden yer değiştirebiliyor mu? Evetse yanlış. |
| Iska cezasız | Mermi sayısı yok. Iska puan düşürmez, combo'yu kırmaz, fazladan ısıtmaz. | Oyuncu yalnızca yer değiştirmek için ateş etse zarar görür mü? Evetse yanlış. |
| Haksız ölüm yok | Ekran dışından vuran, uyarısız ya da kaçışsız saldırı yok. | Oyuncu ölümün sebebini söyleyebiliyor mu? |
| İstenmeyen davranış cezayla itilmez | Yerde bekleyene hasar verilmez; havada kalana çarpan verilir. | Kural oyuncuyu itiyor mu, çekiyor mu? |
| Görmediğini gösterme | Karşılaşılmamış düşman, boss ya da olay menüde ve metinde yer almaz. | Bu ekran bir sürprizi ele veriyor mu? |
| Renk ve ses tek başına bilgi taşımaz | Her bilgi biçim, hareket ya da yazıyla da okunur. | Sesi kapalı, renkleri göremeyen biri anlıyor mu? |

## Nerede yanlış gitti, neyi değiştirdim

### Oyuncu merminin nereye gideceğini göremiyordu

Oyunu ilk kez deneyenler rastgele ateş ediyordu. Merminin düşmana değeceğine inanmıyorlardı.

Önce Rico'nun itileceği yönü gösteren bir ok koydum. Bir gün denedim, olmadı. Görmek istedikleri merminin yoluydu.

Oku kaldırdım, dört ayrı nişan çizgisini yan yana denedim. Seçtiğim çizgi değdiği ilk düşmanda duruyor ve onu halkayla işaretliyor. 5. dalgadan sonra sönüyor, kimse ona alışıp kalmasın diye. İsteyen ayarlardan geri açabiliyor.

Sonraki testte bir oyuncu çizgiyi 5. dalgadan sonra aradığını, ama elinin alıştığını yazdı.

<img src="../images/aim-line.jpg" width="640" alt="3. dalgada nişan çizgisi.">

*3. dalgada nişan çizgisi.*

Öğrendiğim: bir yardım eklemeden önce oyuncunun tam olarak neyi göremediğini soruyorum.

### Düşman dibinde beliriyor gibiydi

Bir test oyuncusu bazı ölümlerin haksız geldiğini söyledi: düşman yanında beliriyordu.

Oyun zaten oyuncudan uzak bir yer seçiyordu. Ama bu oyunda yerinde durmuyorsun. Ateş ediyor, geriye uçuyor ve o noktaya kendin varıyorsun.

Artık oyun Rico'nun az sonra uçacağı yola da bakıyor ve o yolu boş bırakıyor. Düşmanları zayıflatmadım, yalnızca geldikleri yeri değiştirdim.

<img src="../images/clear-path.jpg" width="640" alt="Aydınlık alanda düşman doğmaz: Rico'nun çevresi ve gideceği yol.">

*Aydınlık alanda düşman doğmaz: Rico'nun çevresi ve gideceği yol.*

Öğrendiğim: bu oyunda her kuralı duran oyuncuya göre değil, hareket eden oyuncuya göre denemem gerekiyor.

### Öldüm ama neden öldüğümü anlamadım

Bunu kendim oynarken buldum. Bazen ölüyor, bana neyin değdiğini söyleyemiyordum. Tasarlayan göremiyorsa yeni oyuncu hiç göremez.

Önce beni vuran düşmanın çevresine ince bir halka koydum. Hiçbir şey anlatmadı.

Şimdi arena bir an kararıyor. Yalnızca Rico ve seni vuran düşman aydınlık kalıyor, üstünde adı yazıyor. Skor tablosu bekliyor, "tekrar dene" demeden önce bakabiliyorsun.

<img src="../images/moment-of-death.jpg" width="640" alt="Ölüm anı. Ekrandaki tek yazı düşmanın adı.">

*Ölüm anı. Ekrandaki tek yazı düşmanın adı.*

Öğrendiğim: küçük bir işaret yetmiyorsa onu büyütmek yerine geri kalan her şeyi kısmak daha iyi çalışıyor.

### Başlangıç yavaştı, düşman eklemek işe yaramadı

İlk dalgalar boş geliyordu. 1. dalgaya bir yerine dört düşman koydum. Ertesi gün tekrar baktım, saçmaydı. Yeni bir oyuncu için çok fazlaydı.

Sorun dalgalar arasındaki beklemeymiş. Sayıları eski hâline aldım, araları kısalttım. O günden beri "her dalgada bir düşman fazla" dokunmadığım bir kural.

### Geç dalgalar kulağımı yoruyordu

Uzun turlardan sonra sesten yoruluyordum. Sesi kısmadan önce ölçtüm. Geç dalga, erken dalgayla neredeyse aynı yükseklikteydi. İsabet sesi ise iki kat sık çalıyordu.

Yoran şey tekrarmış. Artık kalabalık dalgalarda tekrar eden sesler yumuşuyor, önemli olanlar net kalıyor.

### Beş dakikada yüz bilgi

Oyun büyüdükçe ipuçları da çoğaldı. Kendi test turlarımdan birinde, yeni bir oyuncuya ilk dakikalarda çok fazla bilgi geldiğini gördüm. Bazıları dövüşün ortasında çıkıyordu. Ben de bunları dalgalara dağıttım.

Şimdi kuralım şu: bir dalga en çok bir yeni şey öğretir, gerisi sonraki dalgayı bekler. Bu kural sıradaki test sürümünde, yeni oyuncularla o zaman deneyeceğim.

### "Akış hep aynı"

Oyunu üniversitede sundum. Hocam ana döngüyü beğendi ama hep aynı hissettirdiğini söyledi. Tekrar oynadım, ben de sıkıldım.

Birkaç dalgada bir değişen bölgeler, gözleri olan karakterler ve kısa süreliğine tek bir kuralı değiştiren özel dalgalar ekledim. Güçlü bir mekanik uzun bir tura yetmedi, etrafında bir şeylerin değişmesi gerekiyordu.

## İlk beş dalga, sırayla

Bir dalga en çok bir yeni şey öğretir. Oyunun ilk beş dalgasında neyin ne zaman geldiği ve neden orada olduğu.

| | Ne geliyor | Neden orada |
|---|---|---|
| 1. dalgadan önce | Nasıl Oynanır kartı: ateşle hareket, havada kalma, ısı. | Oyuncu ilk açılışta doğrudan oyuna girer. |
| 1. dalga | İlk düşman Takipçi ve nişan çizgisi. | Takipçi yalnızca nişan almayı ve hareket etmeyi ister. Çizgi merminin nereye gideceğini gösterir. |
| 2. dalga | Tek ipucu: havada kaldıkça dalga bonusu büyür. Yeni düşman yok. | 1. dalgaya koymadım, oradaki ilk yazılarla çakışmasın diye. |
| 3. dalga | Yeni bir şey yok. | Öğrendiklerinle oynarsın. |
| 4. dalga | Kurallar aynı, diziliş yeni: düşmanlar tek duvardan, Rico'ya uzak olandan gelir. | Yeni şey öğretmeyen dalga da farklı hissettirmeli. Uzak duvardan gelince onları gelirken görürsün. |
| 5. dalga | Dalga bitince nişan çizgisi söner, oyun hazır olduğunu söyler. | Çizgi öğrenmek için var, kalıcı olmamalı. |

Oyunun bugünkü hâli. Sıradaki test sürümüyle gelecek.

## Sırada ne deneyeceğim

Yeni oyuncular ve ilk beş dakika. "Bir dalgada en çok bir yeni şey" kuralı sıradaki test sürümüyle geliyor; yeni oyuncuları onunla oynarken izleyeceğim.
