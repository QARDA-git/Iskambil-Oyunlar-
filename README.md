<div align="center">

# ♠️ Sanal İskambil Oyunları ♥️

**Bilgisayar (PC) ve Android arasında sıfır kurulumla oynanan çok oyunculu klasik Türk iskambil platformu**

[![Sürüm](https://img.shields.io/badge/Sürüm-v1.0-d4a446?style=for-the-badge)](./android/releases/SanalIskambilOyunlari-v1.0.apk)
[![Platform](https://img.shields.io/badge/Platform-Windows%20PC%20%7C%20Android%207.0+-134e3c?style=for-the-badge)](#kurulum-ve-çalıştırma)
[![Ağ](https://img.shields.io/badge/Ağ-Otomatik%20P2P%20Host%20(WebRTC)-991616?style=for-the-badge)](#otomatik-cihaz-host-nasıl-çalışır)
[![Oyunlar](https://img.shields.io/badge/4%20Oyun-Pişti%20•%20Papaz%20Kaçtı%20•%20Pis%20Yedili%20•%20Dost%20Kazığı-2c1810?style=for-the-badge)](#oyunlar-ve-kurallar)

<br/>

<img width="860" height="484" alt="preview" src="https://github.com/user-attachments/assets/a4e9a03c-f073-454f-a57f-0c6ce7aa0bbb" />


</div>

---

## ✨ Öne Çıkan Özellikler

- **Otomatik Cihaz Host (Sıfır Sunucu Kurulumu):** Harici sunucu, hesap veya API anahtarı gerekmez. Oda kuran kişinin kendi **bilgisayarı veya Android telefonu** anında otomatik **Host** olur ve 6 haneli bir oda kodu üretir.
- **Çapraz Platform İnternet & Wi-Fi Oyunu:** PC ve Android'deki arkadaşlarınız aynı Wi-Fi'da olmasanız bile (4G/5G/İnternet) sadece 6 haneli oda kodunu girerek şifreli **WebRTC P2P** bağlantısıyla masaya oturabilir.
- **Çevrimdışı AI Bot Desteği:** İnternetiniz olmasa bile oda kurup **AI Bot Ekle** diyerek 4 oyunu da tek başınıza oynayabilirsiniz.
- **Özgün İskambil Masa Tasarımı & Efektler:** Çuha masa, ahşap çerçeve, Yazboz fişi, animasyonlu açılış ekranı, Pişti darbe sesi + tam masa toz patlaması ve Vale'ye Vale Pişti'de masa kırılma efekti.
- **24 Özel Resimli Portre & Kalıcı Yerel Hesap:** 24 el yapımı portre veya kendi fotoğrafınızı yükleyebilirsiniz. Kullanıcı adınız, portreniz, galibiyet-mağlubiyet istatistikleriniz ve maç geçmişiniz cihazınızda kalıcı olarak saklanır.

---

## 🃏 Oyunlar ve Kurallar

| Oyun | Oyuncu | Öne Çıkan Kurallar & Mekanikler |
| :--- | :---: | :--- |
| **♠️ Pişti** | 2 veya 4 | 51 / 101 / 151 hedef puan, Pişti (+10) & Vale Pişti (+20), özel kartlar (`2♣`, `10♦`, `A`, `J`, çoğunluk +3), kart alma animasyonu, masaya vurma sesi + toz patlama ve Vale Pişti masa kırılma efekti. |
| **♥️ Papaz Kaçtı** | 3 – 6 | 49 kart (sadece `K♠`), **manuel çift eşleştirme**, kart alıp verme animasyonu, kart çektikten sonra **Tamam (Sırayı Geç)** onayı. Son elde `K♠` kalan 1 kişi kaybeder, kurtulan tüm oyuncular kazanır. |
| **♣️ Pis Yedili** | 2 – 6 | `7` (+3 katlamalı ceza), `J` (renk değiştir), `A` (diğer herkese +1), `10` (yön ters), `8` (pas), `TEK!` bildirimi ve unutanı yakalama (+2). |
| **♦️ Dost Kazığı** | 2 – 6 | 52 kart oyuncu sayısına göre eşit bölünür, kalan kartlar ortaya kapalı konur (5 kişide 10'ar + 2 orta; 6 kişide 8'er + 4 orta). İstediğin kartları seçip istediğin değerle kapalı at; `AÇ!` dendiğinde **doğruysa açan, sahteyse atan son kişi** ortadaki tüm kartları alır. |

---

## 🌐 Otomatik Cihaz Host Nasıl Çalışır?

1. **Masa Kur (Host Ol):** **Odalar & Masa** ekranından oyunu seçip **Kartları Dağıt ve Masa Kur** butonuna basın. Cihazınız otomatik olarak yetkili host olur ve 6 haneli oda kodu üretir (örn. `A7K9M2`).
2. **Kodu Paylaş:** Kodu PC veya Android'deki arkadaşlarınıza gönderin.
3. **Masaya Otur:** Arkadaşlarınız **Kulüp Masa Defteri**'ne kodu yazıp **Masaya Otur** dediğinde şifreli WebRTC DataChannel bağlantısı doğrudan host cihazınızla kurulur.
4. **Gizli El Güvenliği:** Kart motoru yalnızca host cihazda çalışır; her oyuncuya sadece kendi kapalı eli gönderilir. Bağlantısı kopan oyuncu aynı kodla koltuğuna geri dönebilir.

---

## 🚀 Kurulum ve Çalıştırma

### 📱 Android (Hazır APK — Önerilen)
1. Hazır imzalı APK dosyasını indirin: [**`android/releases/SanalIskambilOyunlari-v1.0.apk`**](./android/releases/SanalIskambilOyunlari-v1.0.apk) *(Android 7.0+)*
2. Telefonunuzda APK'ya dokunup kurun (gerekirse *"Bilinmeyen kaynaklardan uygulama yükleme"* iznini onaylayın).
3. Hiçbir ayar yapmadan hemen **Masa Kur (Host)** veya **Kodla Katıl** ile oynayın!

*(Kaynak koddan derlemek isterseniz `android/` klasörünü Android Studio ile açabilir veya `./gradlew assembleDebug` çalıştırabilirsiniz — ayrıntılar [`android/README.md`](./android/README.md) içinde.)*

### 💻 Bilgisayar (Windows PC)
**Gereksinimler:** Python 3.10+

```bash
cd bilgisayar
pip install -r requirements.txt
python desktop_app.py
```
veya doğrudan `bilgisayar/baslat.bat` dosyasına çift tıklayın.

---

## 📂 Proje Yapısı

```text
├── bilgisayar/              # PC masaüstü başlatıcısı (desktop_app.py, baslat.bat), oyun motorları ve web arayüzü
│   ├── desktop_app.py       # PyWebView penceresi + kalıcı yerel hesap API'si (%APPDATA%)
│   ├── engines/             # Referans Python oyun motorları
│   └── web/                 # HTML/CSS/JS istemcisi, gömülü PeerJS P2P, Pişti 60fps FX & 24 portre
├── android/                 # Bağımsız Android Studio / Gradle (Kotlin + WebViewAssetLoader) projesi
│   ├── app/                 # Kotlin WebView köprüsü, SharedPreferences yerel kayıt, titreşim & gömülü web varlıkları
│   └── releases/            # Kuruluma hazır imzalı SanalIskambilOyunlari-v1.0.apk
├── docs/                    # README tanıtım GIF'i (preview.gif)
└── .github/workflows/       # Otomatik Android APK derleme GitHub Actions iş akışı
```
