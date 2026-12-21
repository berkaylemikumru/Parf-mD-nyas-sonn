ParfümDünyası
=============

ParfümDünyası, kullanıcıların kadın, erkek ve unisex parfüm koleksiyonlarını inceleyebildiği, koku notalarına göre anlık arama ve filtreleme yapabildiği, kişisel tercihlerine göre parfüm önerisi alabildiği duyarlı (responsive) bir web uygulamasıdır.

Bu proje, İstanbul Arel Üniversitesi – Web Programlama (MBLP213) dersi dönem sonu projesi kapsamında geliştirilmiştir.

ÖZELLİKLER
----------
- Duyarlı (Responsive) Tasarım: Masaüstü, tablet ve mobil cihazlarla tam uyumlu koyu ve altın temalı modern arayüz.
- Dinamik Ürün Kataloğu (urunler.html): Kategoriye (Kadın, Erkek, Unisex) göre filtreleme ve parfüm adı/koku notasına göre anlık arama.
- Kişisel Koku Rehberi (koku-rehberi.html): Sevilen koku ailesi ve kullanım zamanına (gündüz/gece) göre özel parfüm önerisi ve tek tıkla sepete ekleme.
- Kalıcı Alışveriş Sepeti (sepet.html): Tarayıcı localStorage hafızası sayesinde sayfalar arası geçişte ve yenilemede korunan sepet; adet artırma/azaltma, ürün silme ve 2.000 TL üzeri ücretsiz kargo hesaplaması.
- Form Doğrulama (iletisim.html): Ad-soyad, e-posta formatı ve mesaj uzunluğu için JavaScript tabanlı anlık doğrulama (validation).

KULLANILAN TEKNOLOJİLER
-----------------------
- HTML5: Semantik sayfa yapısı
- CSS3: Flexbox, CSS Grid, CSS değişkenleri ve medya sorguları (Media Queries)
- JavaScript (ES6+): Dinamik DOM manipülasyonu, olay yönetimi, localStorage API ve form doğrulama
- Araçlar: Visual Studio Code, Git & GitHub Pages

PROJE KLASÖR YAPISI
-------------------
ParfumDunyasi/
  index.html          - Ana sayfa ve öne çıkan parfümler
  urunler.html        - Tüm ürünler, kategori filtreleme ve arama
  koku-rehberi.html   - Kişisel koku testi ve öneri aracı
  sepet.html          - Alışveriş sepeti ve sipariş özeti
  iletisim.html       - Doğrulamalı iletişim formu
  css/
    style.css         - Genel stil ve responsive tasarım kuralları
  js/
    app.js            - Ürün verileri, sepet yönetimi ve form doğrulama
  images/             - Parfüm şişesi ve banner SVG görselleri
  README.txt          - Proje dokümantasyonu

KURULUM VE ÇALIŞTIRMA
---------------------
Projeyi yerel bilgisayarınızda çalıştırmak için herhangi bir sunucu kurulumuna gerek yoktur:
1. Bu depoyu bilgisayarınıza klonlayın veya ZIP olarak indirin:
   git clone https://github.com/kullaniciadi/ParfumDunyasi.git
2. ParfumDunyasi klasörünü açın.
3. index.html dosyasına çift tıklayarak tarayıcınızda görüntüleyin.

CANLI DEMO
----------
Uygulamaya GitHub Pages üzerinden erişebilirsiniz:
https://kullaniciadi.github.io/ParfumDunyasi/ (Kendi GitHub kullanıcı adınızla güncelleyiniz)

GELİŞTİRİCİ
-----------
Berkay Lemi Kumru
İstanbul Arel Üniversitesi – Meslek Yüksekokulu / Bilgisayar Programcılığı Programı