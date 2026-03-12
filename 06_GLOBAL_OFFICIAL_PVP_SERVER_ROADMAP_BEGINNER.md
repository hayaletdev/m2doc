# 06 — Global PvP Sunucu Yol Haritası (Basit Anlatım)

Bu dosya, bu kaynaktan **dünyaya açılabilecek kalitede bir PvP sunucu** çıkarmak için izlenmesi gereken adımları basitçe sıralar.

## Faz 1 — Kaynağı Ayağa Kaldır ve Gözlemle

- Sunucuyu stabil bir şekilde çalıştır.
- Oyuncular neden kopuyor, nerede crash oluyor, hangi işlemler yavaşlıyor bunları logla.
- Tek bir “standart derleme ayarı” belirle ve onun üzerinde çalış.

Hedef:  
“Sunucu rastgele çökmesin, sorun çıktığında nedenini görebileyim.”

## Faz 2 — Güvenlik Sıkılaştırma

- Eşya kopyalama, gereksiz teleport, trade/depodan kaynaklı bug’lar gibi açıkları azalt.
- Kritik işlemler için tek kontrol noktasından (ActionGuard) geç.
- Görev script’lerini güvenli hale getir (ağır/tehlikeli fonksiyonları kısıtla).

Hedef:  
“Sunucu kötü niyetli oyunculara karşı daha dayanıklı olsun.”

## Faz 3 — Temel Oynanışı Dengele

- Hareket, saldırı, hasar, eşya kullanımı ve görev akışında “tuhaf” davranışları düzelt.
- Hatalı pozisyon, yanlış hasar, yanlış eşya düşmesi gibi temel problemleri azalt.

Hedef:  
“Sunucu güvenilir hissettirsin; her seferinde aynı davranışı versin.”

## Faz 4 — PvP Denge Sistemi Kur

- Savaş hesaplarını (hasar, direnç, bonuslar) okunabilir ve ayarlanabilir hale getir.
- PvP (oyuncu vs oyuncu) ile PvE (oyuncu vs canavar) kurallarını net ayır.
- Küçük ayarlarla PvP meta’sını test edebileceğin bir yapı kur.

Hedef:  
“PvP’yi patch patch ayarlayabileyim, her şey birbirine karışmasın.”

## Faz 5 — Ekonomi Tasarımı

- Gold/para üretimi ve harcanması arasındaki dengeyi incele.
- Oyuncuların para harcayacağı alanlar (sink) tasarla:
  - Refine,
  - Onarım,
  - Kozmetik vb.
- Pazar/takas hareketlerini logla; hileli ticaret yollarını izle.

Hedef:  
“Ekonomi şişmesin, uzun vadede ayakta kalabilsin.”

## Faz 6 — İlerleyiş (Progression) Tasarımı

- Seviye atlama hızı, eşya güçlenme eğrisi, yeni oyuncu başlangıcı gibi konuları ayarla.
- “Pay-to-win” hissi yaratmadan, emek harcayanın ilerleyebileceği bir yapı kur.

Hedef:  
“Yeni başlayanlar oyunda tutunsun, tecrübeli oyuncular da sıkılmasın.”

## Faz 7 — İçerik Sistemleri

- Arena modları, etkinlik zindanları, sezonluk etkinlikler gibi sistemleri net kurallarla tasarla.
- Ödül sistemlerini kötüye kullanımı zor olacak şekilde ayarla.

Hedef:  
“Oyunculara sürekli geri dönüş sebebi verecek içerik altyapısı olsun.”

## Faz 8 — Anti-Hile / Anti-Exploit Geliştirme

- Oyuncu davranışlarını izle:
  - Çok hızlı paket gönderenler,
  - Anlamsız ticaret yapanlar,
  - Şüpheli hareket/hasar desenleri.
- Speedhack tespiti gibi kontrolleri güçlendir.

Hedef:  
“Hile yapanlar tespit edilsin ve engellensin.”

## Faz 9 — İzleme ve Operasyon

- Sunucunun durumunu anlık görebileceğin paneller kur:
  - Çevrimiçi oyuncu sayısı,
  - Crash/kopma oranları,
  - DB gecikmesi.
- Alarm sistemleri kur:
  - Örneğin: crash sayısı belli bir eşiği geçerse haber ver.

Hedef:  
“Sorun çıktığında anında fark edebileyim ve hızlı müdahale edebileyim.”

## Faz 10 — Global Yayına Hazırlık

- Yük (load) testleri yap:
  - Aynı anda binlerce oyuncu bağlanınca ne oluyor?
- Farklı bölgeler (region/kanal) için ayarları ve sunucu planlamasını yap.
- Yedekleme, geri yükleme, felaket kurtarma senaryolarını dene.

Hedef:  
“Dünya çapında açılış gününde sunucu ayakta kalsın ve toparlanabilir olsun.”

