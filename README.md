> *“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”*  
> — **Bediüzzaman Said Nursî**

<!-- TEKNOFEST-README-HEADER: v1 -->
<a id="ust"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg" />
  <img alt="Yer İstasyonu Yazılımı (Ground Station) banner" src="./docs/assets/banner-dark.svg" width="100%" />
</picture>

<h1>Yer İstasyonu Yazılımı (Ground Station)</h1>

<p><strong>TEKNOFEST 2026 için geliştirilen açık mühendislik projesi.</strong></p>

<p>
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-E30A17?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/README-TECHNICAL-0B192C?style=for-the-badge" alt="Technical README" />
  <a href="https://github.com/bahattinyunus/teknofest-rocket-ground-station/commits/main"><img src="https://img.shields.io/github/last-commit/bahattinyunus/teknofest-rocket-ground-station?style=for-the-badge&color=06B6D4&label=SON%20COMMIT" alt="Son commit" /></a>
</p>

<p>
  <a href="#proje-ozeti"><strong>Özet</strong></a> •
  <a href="#mimari-ve-teknik-kapsam"><strong>Mimari</strong></a> •
  <a href="#dogrulama-ve-metrikler"><strong>Metrikler</strong></a> •
  <a href="#kurulum-ve-calistirma"><strong>Kurulum</strong></a> •
  <a href="#guvenli-kullanim"><strong>Güvenlik</strong></a>
</p>

</div>

---

<a id="proje-ozeti"></a>
## Proje Özeti

> [!IMPORTANT]
> **Yarışma bağlamı:** TEKNOFEST 2026
> **Depo:** [`bahattinyunus/teknofest-rocket-ground-station`](https://github.com/bahattinyunus/teknofest-rocket-ground-station)
> **Kapsam:** Bu README, teknik hakemin ilk incelemesinde projenin amacı, çalıştırılabilirliği ve doğrulama durumunu hızlıca değerlendirebilmesi için standardize edilmiştir.

Bu proje, **Teknofest Roket Yarışması** kapsamında geliştirilen roketin uçuş verilerini (telemetri) anlık olarak almak, görselleştirmek ve kaydetmek için tasarlanmış profesyonel bir yer istasyonu yazılımıdır. Roket ve faydalı yükten gelen telemetri verilerini gerçek zamanlı olara.

> **Kaynak içerik:** Aşağıdaki özgün dokümantasyon, proje ayrıntılarının asıl kaynağıdır. Bu üst bölüm yalnızca ortak TEKNOFEST sunum standardını sağlar; proje metrikleri ve iddiaları mevcut içerikteki kanıtlarla birlikte değerlendirilmelidir.

<a id="mimari-ve-teknik-kapsam"></a>
## Mimari ve Teknik Kapsam

Bu depodaki modüller, çalışma akışları ve sistem sınırları için aşağıdaki özgün README bölümlerine bakın. Yeni teknik iddialar eklenmemiş; proje sahibinin mevcut dokümantasyonu korunmuştur.

```mermaid
flowchart LR
    A[Veri / Sensör / Girdi] --> B[İşleme ve Karar Katmanı]
    B --> C[Çıktı / Kontrol / Görselleştirme]
    C --> D[Loglama ve Doğrulama]
    D -. geri besleme .-> B
    classDef input fill:#0B192C,stroke:#06B6D4,color:#F8FAFC
    classDef core fill:#1E293B,stroke:#E30A17,color:#F8FAFC
    classDef output fill:#0F172A,stroke:#10B981,color:#F8FAFC
    class A input
    class B core
    class C,D output
```

<a id="dogrulama-ve-metrikler"></a>
## Doğrulama ve Metrikler

> [!NOTE]
> Metrik değerleri, test koşulları veya saha sonuçları bu otomatik üst bölümde uydurulmamıştır. Projeye özgü ölçümler aşağıdaki özgün dokümantasyonda mevcutsa oradan alınmalıdır; yoksa gerçek test sonuçlarıyla güncellenmelidir.

| Kontrol alanı | Beklenen kanıt | Durum |
| :--- | :--- | :---: |
| Kurulum | Bağımlılıklar ve çalıştırma komutu | README aşağıda |
| Test / simülasyon | Tekrarlanabilir test veya demo adımı | Projeye göre |
| Performans | Donanım, veri seti ve ölçüm yöntemiyle birlikte metrik | Projeye göre |
| Güvenilirlik | Hata senaryosu, log ve geri kazanım davranışı | Projeye göre |

<a id="kurulum-ve-calistirma"></a>
## Kurulum ve Çalıştırma

Projenin gerçek kurulum, kullanım ve test komutları özgün README içeriğinde aşağıda korunmuştur. Donanım veya hareketli aktüatör içeren projelerde ilk denemeleri simülasyon, kuru çalışma veya güvenli test düzeneğinde yapın.

<a id="guvenli-kullanim"></a>
## Güvenli Kullanım

> [!WARNING]
> Uçuş, roket, sualtı, otonom araç, yüksek gerilim, tıbbi veya siber güvenlik bağlamındaki bileşenleri yalnızca yetkili ekip, uygun test ortamı ve ilgili mevzuata uygun prosedürlerle çalıştırın. Gerçek sistemde denemeden önce simülasyon/kuru çalışma ve geri dönüş planı kullanın.

---

<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-roket-yer-istasyonu`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->




# Yer İstasyonu Yazılımı (Ground Station)

![Ground Station Banner](assets/banner.png)

<div align="center">

![Language](https://img.shields.io/badge/Language-Python%203-blue)
![GUI](https://img.shields.io/badge/Framework-PyQt5-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

## 📌 Hakkında
Bu proje, **Teknofest Roket Yarışması** kapsamında geliştirilen roketin uçuş verilerini (telemetri) anlık olarak almak, görselleştirmek ve kaydetmek için tasarlanmış profesyonel bir yer istasyonu yazılımıdır. Roket ve faydalı yükten gelen telemetri verilerini gerçek zamanlı olarak alır, TEKNOFEST'in resmi yer istasyonuna aktarır ve görselleştirir.

---

## 📸 Ekran Görüntüleri

<table align="center">
  <tr>
    <td align="center">
      <img src="https://user-images.githubusercontent.com/96130124/230311087-ecfb6409-4e6f-4962-84a1-6cf7552a0008.png" alt="Ana Ekran" width="700"/>
      <br/>
      <b>Ana Kontrol Paneli</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://user-images.githubusercontent.com/96130124/230311111-53267551-550e-41d4-b866-f125eb5ca949.png" alt="Bağlantı Ekranı" width="700"/>
      <br/>
      <b>Port Bağlantı Ayarları</b>
    </td>
  </tr>
</table>

---

## ✨ Özellikler

- **Gerçek Zamanlı Veri Görselleştirme**
  - İrtifa, hız, ivme ve sıcaklık grafikleri
  - Gyro (açısal hız) verileri
  - Sensör değerlerinin anlık gösterimi
- **Harita Entegrasyonu**
  - Folium kütüphanesi ile interaktif harita
  - Roket ve faydalı yük konumlarının canlı takibi
- **Seri Port İletişimi**
  - XBee/LoRa modülleri üzerinden veri okuma
  - Ayarlanabilir baud rate ve port seçenekleri
- **TEKNOFEST Veri Formatı**
  - Resmi protokole uygun paket oluşturma ve checksum hesaplama
- **Durum Takibi**
  - Roket durumunu (Rampa, Yükselme, Paraşüt, İniş) izleme
  - Manuel paraşüt tetikleme kontrolleri

## 🛠 Gereksinimler

Proje aşağıdaki Python kütüphanelerini kullanır (detaylar için `requirements.txt`):
- `Python 3.7+`
- `PyQt5`: Grafik Arayüz (GUI)
- `PySerial`: Seri Port iletişimi
- `Folium`: Harita
- `PyQtGraph`: Gerçek zamanlı grafikler
- `PyQtWebEngine`: Harita motoru

## 📥 Kurulum & Çalıştırma

1. **Repoyu Klonlayın**:
   ```bash
   git clone https://github.com/bahattinyunus/teknofest-roket-yer-istasyonu.git
   cd teknofest-roket-yer-istasyonu
   ```

2. **Bağımlılıkları Yükleyin**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Uygulamayı Başlatın**:
   ```bash
   python main.py
   ```
   Donanım olmadan gerçekçi uçuş simülasyonu ile test etmek için:
   ```bash
   python main.py --simulate
   ```
   Birim testlerini çalıştırmak için:
   ```bash
   python -m unittest discover -s tests -v
   ```

## 🎯 Kullanım

1. **Port Ayarları**: Menüden COM portunu ve Baud Rate'i seçip "Bağlan" deyin.
2. **İzleme**: Bağlantı sonrası veriler grafiklere ve haritaya otomatik akar.
3. **Kontrol**: Paraşüt tetikleme butonları aktif hale gelir.

## 🗂️ Dosya Yapısı

```
├── main.py                          # Ana uygulama dosyası (--simulate destekli)
├── yeristasyonu.py                  # Ana pencere UI tanımı
├── bağlantı_penceresi.py            # Port ayarları UI tanımı
├── bağlantı_penceresi_fonksiyon.py  # Port ayarları pencere mantığı
├── data.py                          # TEKNOFEST 78-bayt paket kodlama/çözme ve checksum
├── telemetry.py                     # Telemetri modeli, hız/apogee takibi ve CSV kayıtçı
├── simulator.py                     # Fizik tabanlı donanımsız uçuş simülatörü
├── tests/                           # Birim testleri (unittest)
├── assets/                          # Görsel varlıklar (Banner vb.)
└── requirements.txt                 # Bağımlılık listesi
```

## 🎓 Teknik Detaylar
- **Mimari**: MVC (Model-View-Controller) yapısı
- **İş Parçacığı**: Thread-safe veri işleme ve GUI güncelleme

## 🤝 Katkıda Bulunma
Katkılarınızı bekliyoruz! Lütfen `CONTRIBUTING.md` dosyasını inceleyin.

## 📄 Lisans
Bu proje **MIT Lisansı** ile korunmaktadır. Detaylar için `LICENSE` dosyasına bakınız.

---

<div align="center">

### 🔗 İlgili Projeler
**[🚀 Roket Aviyonik Yazılımı](https://github.com/koesan/Teknofest_roket_ana_aviyonik_kodu)**

*Bu proje Teknofest Roket Yarışması için geliştirilmiştir.*
**⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın! ⭐**

</div>




<h3 align="center">TEKNOFEST Projesi</h3>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">
<img src="./assets/teknofest-project-footer.svg" width="100%" alt="teknofest-roket-yer-istasyonu — TEKNOFEST Arat Dynamics" />
<br/>
<sub><a href="https://www.teknofest.org/"><strong>TEKNOFEST</strong></a> · <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a> · <a href="#readme">↑ Başa Dön</a></sub>
</div>
<!-- /ARAT-DYNAMICS-BRAND -->

---

<p align="center">
  <em>“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”</em><br>
  <sub>— Bediüzzaman Said Nursî</sub>
</p>
