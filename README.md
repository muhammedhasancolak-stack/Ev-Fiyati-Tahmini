# Ev Fiyatı Tahmini

**Veri Bilimi ve Uygulamalı Makine Öğrenmesi**: Proje 18
**Öğrenci:** Muhammet Hasan Ali Çolak — 363425016

Konutun yapısal özellikleri, oda sayısı, kat durumu ve konum verilerinden satış fiyatını tahmin eden makine öğrenmesi projesi ve API.

**Sonuç:** Doğrusal Regresyon modeli test kümesinde **R² = 0.928**, **RMSE ≈ 21,070 USD** elde etti. Detaylar için [`reports/RAPOR.md`](reports/RAPOR.md) dosyasına bakın.

## Klasör Yapısı

```
Ev-Fiyati-Tahmini/
├── data/
│   ├── raw/ames_housing.csv        # Ham veri seti (2930 ev, 82 sütun)
│   └── processed/ev_temiz.csv      # Temizlenmiş veri (Adım 1 çıktısı)
├── src/
│   ├── ayarlar.py                  # Yollar, sütun eşlemesi, özellik listeleri
│   ├── ozellikler.py               # Özellik türetme (eğitim + API ortak)
│   ├── veri_hazirlama.py           # Adım 1
│   ├── eda.py                      # Adım 2
│   ├── modeller.py                 # Model pipeline'ları
│   ├── modelleme.py                # Adım 3
│   ├── degerlendirme.py            # Adım 4
│   └── api.py                      # Adım 5 (FastAPI)
├── models/en_iyi_model.joblib      # Kaydedilen en iyi model
├── reports/                        # Rapor, adım özetleri ve grafikler
├── tests/test_api.py               # API testleri
├── PLAN.md                         # Proje planı
└── requirements.txt
```

## Kurulum ve Çalıştırma

```bash
pip install -r requirements.txt
```

Adımlar sırayla çalıştırılır:

```bash
python src/veri_hazirlama.py   # 1. Veri hazırlama
python src/eda.py              # 2. İstatistik ve EDA
python src/modelleme.py        # 3. Modelleme
python src/degerlendirme.py    # 4. Değerlendirme ve iyileştirme
```

API'yi başlatmak için:

```bash
uvicorn src.api:app --reload
```

Tarayıcıda `http://127.0.0.1:8000/docs` adresini açın. `POST /tahmin` uç noktasını "Try it out" ile deneyebilirsiniz.

API testleri:

```bash
pytest -q
```

## Veri Seti

**Ames Housing:** Dean De Cock (2011), *Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project*, Journal of Statistics Education 19(3). Hedef değişken `SalePrice` (USD).

| Proje gereksinimi | Kullanılan sütunlar |
|---|---|
| Yapısal özellikler | yaşam alanı, bodrum alanı, arsa alanı, garaj, genel kalite/durum, yapım yılı, mutfak kalitesi |
| Oda sayısı | toplam oda, yatak odası, tam/yarım banyo |
| Kat durumu | ev stili (1Story, 2Story, 1.5Fin…), 1. ve 2. kat alanları |
| Konum | mahalle (28), imar bölgesi |
