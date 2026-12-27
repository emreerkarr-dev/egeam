Egea Cockpit PWA (index.html)

Fiat Egea (2017 Urban, 1.6 E-Torq) aracında konsola sabitlenen iPhone üzerinden Bluetooth ses bağlantısıyla kullanılmak üzere tasarlanmış, sürüş güvenliği odaklı, tek dosyalık (HTML5 / CSS3 / Vanilla JS) ve offline-ready Araç Kokpiti (Car Dashboard) web uygulamasıdır.

Fabrika çıkışlı 5 inç Uconnect ünitesinin kilitli yazılım sınırlarına takılmadan; GPS hız göstergesi, Türkçe sesli komut merkezi, derin bağlantılı navigasyon kısayolları, internet radyosu ve localStorage tabanlı araç takip modüllerini tek bir index.html dosyasında toplar.

Öne Çıkan Özellikler
Sürüş Odaklı Kokpit Düzeni: Yatay (landscape) 3 sütunlu grid mimarisi, saf siyah (#000000) zemin, buz mavisi (#00D2FF) vurgular ve en az 64×64px dokunmatik hedefler.
Gerçek Zamanlı GPS Hız Göstergesi: navigator.geolocation.watchPosition ile anlık km/h gösterimi; sinyal veya izin olmadığında -- km/h durumu ve üst paneldeki GPS göstergesi üzerinden test/simülasyon modu.
Ekran Açık Kalma Koruması: Screen Wake Lock API (navigator.wakeLock.request('screen')) ile sürüş boyunca ekran kararmasını engelleme ve görünürlük değişiminde yeniden kilitleme.
Türkçe Sesli Komut Merkezi: Web Speech API (tr-TR) algılama ve speechSynthesis sesli geri bildirimi:
"Eve git" / "Ev" → Kayıtlı ev konumunu haritada açar.
"Radyoyu aç" / "Oynat" ve "Durdur" / "Sustur" → Ses akışını kontrol eder.
"Aracı buraya park ettim" / "Park et" → Mevcut GPS koordinatını localStorage üzerine kaydeder.
"Yakıt notu al [tutar]" → Tutarı ayıklayıp tarih/saat ile yakıt geçmişine ekler.
"Bakım" / "Durum" → Kayıtlı bakım ve son yakıt bilgilerini sesli özetler.
Akıllı Navigasyon Başlatıcı: Ev, iş ve kayıtlı rotaları Apple Haritalar (maps://), Google Maps (comgooglemaps://) veya Yandex Navi (yandexnavi://) derin bağlantılarıyla tetikleme.
Radyo & Medya Kontrolü: HTML5 <audio> tabanlı oynatıcı, hazır Türkçe radyo akışları ve özel stream URL ekleme desteği.
Yerel Araç Takip & Ayarlar (localStorage):
Park konumu kaydı ve "Aracıma Yürü" kısayolu
Yakıt geçmişi (TL, litre, KM ekleme/silme)
Bakım KM takibi, lastik basıncı, plaka ve acil durum bilgileri
Konum, varsayılan harita uygulaması ve kanal ayarları modalı
Kurulum ve Kullanım
index.html dosyasını deponun kök dizinine ekleyin.
GitHub Pages üzerinden yayınlayın (HTTPS bağlantısı Geolocation, Wake Lock ve mikrofon izinleri için gereklidir).
iPhone Safari üzerinden sayfanı açın, Paylaş → Ana Ekrana Ekle adımıyla tam ekran PWA olarak sabitleyin.
Telefonu Bluetooth ile Egea Uconnect ünitesine bağlayın; isterseniz iPhone Kestirmeler (Shortcuts) otomasyonuyla Bluetooth bağlantısında otomatik açılacak şekilde ayarlayın.
Mimari ve Depolama Notları
Harici framework, CDN veya backend sunucu bağımlılığı yoktur; tüm veri kalıcılığı tarayıcı içi localStorage üzerinde tutulur.
Mikrofon veya konum izinleri reddedildiğinde arayüz kilitlenmez; durum/toast bildirimleriyle fallback moduna geçer.
Sürüş güvenliği için rota, kanal ve ayar düzenlemelerini araç park halindeyken yapın.
