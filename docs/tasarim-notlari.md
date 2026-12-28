# Recoil Arena: tasarım notları

Mehmet Kutay Tekoğlu. [English](design-notes.md)

## Beş kural

Her yeni fikir bunlara uymak zorunda. Uymuyorsa ya değiştiriyorum ya bırakıyorum.

| Kural | Anlamı | Neden |
|---|---|---|
| Ateş etmek harekettir | Yürüme, zıplama ya da atılma tuşu yok. | Ateş etmeden hareket edebilseydin oyunun asıl sorusu kaybolurdu. |
| Iskalamanın bedeli yok | Iska puanı düşürmez, combo'yu bozmaz. | Boşa atış bir zıplamadır. Onu cezalandırmak hareketi cezalandırmak olur. |
| Haksız ölüm yok | Ekran dışından ya da uyarısız vuran bir şey yok. | Neden öldüğünü söyleyebilmelisin. |
| Bir tur daha | Turun sonunda neye yaklaştığın görünür. | Kaybetmek bir sonraki denemeyi istetmeli. |
| Hiçbir şey öğretilmeden gelmez | Yeni düşman önce tek başına ve kısa bir kartla gelir. | Kalabalığın ortasında öğrenilmez. |

## Nerede yanlış gitti, neyi değiştirdim

### Oyuncu merminin nereye gideceğini göremiyordu

Oyunu ilk kez deneyenler rastgele ateş ediyordu. Merminin düşmana değeceğine inanmıyorlardı.

Kafa karıştıranın geri tepme olduğunu sandım, Rico'nun itileceği yönü gösteren bir ok çizdim. Yanlış soruya cevap vermişim. Görmek istedikleri merminin yoluydu.

Oku kaldırdım, dört ayrı nişan çizgisini yan yana denedim. Seçtiğim çizgi değdiği ilk düşmanda duruyor ve onu halkayla işaretliyor. 5. dalgadan sonra kapanıyor, kimse ona alışıp kalmasın diye.

<img src="../images/aim-line.jpg" width="640" alt="3. dalgada nişan çizgisi.">

*3. dalgada nişan çizgisi.*

### Düşman dibinde beliriyor gibiydi

Bir test oyuncusu bazı ölümlerin haksız geldiğini söyledi: düşman yanında beliriyordu.

Oyun zaten oyuncudan uzak bir yer seçiyordu. Ama bu oyunda yerinde durmuyorsun. Ateş ediyor, geriye uçuyor ve o noktaya kendin varıyorsun.

Artık oyun Rico'nun az sonra uçacağı yola da bakıyor ve o yolu boş bırakıyor. Düşmanları zayıflatmadım, yalnızca geldikleri yeri değiştirdim.

<img src="../images/clear-path.jpg" width="640" alt="Aydınlık alanda düşman doğmaz: Rico'nun çevresi ve gideceği yol.">

*Aydınlık alanda düşman doğmaz: Rico'nun çevresi ve gideceği yol.*

### Öldüm ama neden öldüğümü anlamadım

Bunu kendim oynarken buldum. Bazen ölüyor, bana neyin değdiğini söyleyemiyordum. Tasarlayan göremiyorsa yeni oyuncu hiç göremez.

Önce beni vuran düşmanın çevresine ince bir halka koydum. Hiçbir şey anlatmadı.

Şimdi arena bir an kararıyor. Yalnızca Rico ve seni vuran düşman aydınlık kalıyor, üstünde adı yazıyor. Skor tablosu bekliyor, "tekrar dene" demeden önce bakabiliyorsun.

<img src="../images/moment-of-death.jpg" width="640" alt="Ölüm anı. Ekrandaki tek yazı düşmanın adı.">

*Ölüm anı. Ekrandaki tek yazı düşmanın adı.*

### Başlangıç yavaştı, düşman ekledim

İlk dalgalar boş geliyordu. 1. dalgaya bir yerine dört düşman koydum. Ertesi gün tekrar baktım, saçmaydı. Yeni bir oyuncu için çok fazlaydı.

Sorun dalgalar arasındaki beklemeymiş. Sayıları eski hâline aldım, araları kısalttım. O günden beri "her dalgada bir düşman fazla" dokunmadığım bir kural.

### Geç dalgalar kulağımı yoruyordu

Uzun turlardan sonra sesten yoruluyordum. Sesi kısmadan önce ölçtüm. Geç dalga, erken dalgayla neredeyse aynı yükseklikteydi. İsabet sesi ise iki kat sık çalıyordu.

Yoran şey yükseklik değil, tekrarmış. Artık kalabalık dalgalarda tekrar eden sesler yumuşuyor, önemli olanlar net kalıyor.

### Beş dakikada yüz bilgi

Oyun büyüdükçe ipuçları da çoğaldı. Kendi test turlarımdan birinde, yeni bir oyuncuya ilk dakikalarda çok fazla bilgi geldiğini gördüm. Bazıları dövüşün ortasında çıkıyordu.

Artık bir dalga en çok bir yeni şey öğretiyor, gerisi bekliyor. Bunu yeni oyuncularla henüz denemedim. Sıradaki testim bu.

### "Akış hep aynı"

Oyunu üniversitede sundum. Hocam ana döngüyü beğendi ama hep aynı hissettirdiğini söyledi. Tekrar oynadım, ben de sıkıldım.

Birkaç dalgada bir değişen bölgeler, gözleri olan karakterler ve kısa süreliğine tek bir kuralı değiştiren özel dalgalar ekledim. Güçlü bir mekanik uzun bir tura yetmedi, etrafında bir şeylerin değişmesi gerekiyordu.

## Sırada ne deneyeceğim

Yeni oyuncular ve ilk beş dakika. Oyunun aynı anda ne kadar şey öğrettiğini değiştirdim ama şimdiye kadar yalnızca kendim denedim.
