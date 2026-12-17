# Konum Alarmı

Belirlediğiniz konuma yaklaştığınızda ekran kilitli ve telefon sessizde/titreşimde olsa bile sizi uyandıran Android konum bazlı alarm uygulaması.

## Özellikler

- **Arka Plan Konum Takibi:** Ekran kapalıyken ve uygulama arka plandayken bile mesafe takibini sürdürür.
- **Yerel Alarm Ses Kanalı (`STREAM_ALARM`):** Android'in kendi alarm ses kanalını kullanarak telefon sessizde veya Rahatsız Etmeyin modundayken de çalar.
- **Hibrit Yer & Adres Arama:** Google Places API (New) ile Türkiye'deki özel hastane, site ve yerel noktaları arar; kota/hata durumunda otomatik olarak OpenStreetMap (Photon) servisine geçer.
- **Favori Duraklar:** Sık kullanılan duraklar (Ev, İş, Okul vb.) cihaz içinde saklanır; haritada sarı pin olarak görünür ve çevrimdışıyken bile seçilebilir.
- **Esnek Yarıçap Seçimi:** `500 m`, `1 km`, `2 km` ve `5 km` alarm yarıçapı seçenekleri ile görsel çember.

## Kullanılan Teknolojiler

- **Mobil:** React Native, Expo SDK 58, TypeScript
- **Harita & Konum:** `react-native-maps`, `expo-location`, `expo-task-manager`
- **Yerel Modül:** Özel Android Kotlin `STREAM_ALARM` oynatıcısı (`MediaPlayer` + `PARTIAL_WAKE_LOCK`)
- **API & Güvenlik:** Cloudflare Workers (Places API proxy & IP rate limiting), Google Places API (New), Photon (OpenStreetMap)

## Gizlilik Politikası

Uygulamanın gizlilik politikasına buradan ulaşabilirsiniz:  
[Gizlilik Politikası](https://iremgngr.github.io/konum-alarmi-app/privacy-policy.html)

## Ekran Görüntüleri

*(Yakında eklenecek)*