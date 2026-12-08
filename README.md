# 🏨 Otel İdarəetmə Sistemi — Data Analitika və Power BI Hesabatı (2024–2026)

Bu layihə **"Verilənlərin strukturu və alqoritmlər"** fənni çərçivəsində hazırlanmış referat və portfolio işidir. Layihədə **Otel İdarəetmə Sistemi** üzrə **Star Schema** arxitekturasında qurulmuş 6 cədvəlli verilənlər bazası (**10,600+ sətir**) emal edilərək **3 səhifəlik** Power BI hesabatına (`.pbix`) çevrilmişdir.

---

## 📊 Əsas Göstəricilər (KPI)
* **Ümumi Otel Gəliri:** 3.90 mln AZN *(Otaqlar: 3.32 mln AZN | Əlavə Xidmətlər: 580 min AZN)*
* **Orta Günlük Tarif (ADR):** 251.19 AZN *(Yay pik dövrü: 282.26 AZN, qışa nisbətən +23.0%)*
* **Satılmış Otaq Gecələri:** 12,884 | **Tamamlanma Faizi:** 81.5% | **Ləğvetmə Faizi:** 14.1%
* **Ümumi Kanal Komissiyaları:** 294.7 min AZN *(otaq gəlirinin 8.9%-i)*
* **Orta Qonaq Reytinqi:** 4.33 / 5.0 *(10 ölkədən 1,500 qonaq üzrə)*

---

## 🗂️ Verilənlər Modeli (Star Schema)

| Cədvəl Adı | Sətir Sayı | Məzmun |
| :--- | :---: | :--- |
| `Fact_Bookings` | 5,000 | Rezervasiyalar, gecəlik tariflər, endirimlər, komissiyalar, statuslar, reytinqlər |
| `Fact_ExtraServices` | 3,000 | Restoran, Spa, Otaq xidməti, Transfer, Konfrans zalı, Çamaşırxana, Mini-bar |
| `Dim_Guests` | 1,500 | Ölkə, loyallıq səviyyəsi (Bronze–Platinum), yaş qrupu, qonaq seqmenti |
| `Dim_Date` | 1,096 | 2024–2026 təqvim göstəriciləri (İl, Rüb, Ay, Mövsüm, Həftəsonu) |
| `Dim_Rooms` | 60 | 5 otaq kateqoriyası (Standart-dan Prezident Lüks-ə qədər), mərtəbə, baza qiyməti |
| `Dim_Channels` | 6 | Booking.com, Birbaşa Sayt, Expedia, Korporativ, Yerində, Agentlik |

---

## 📈 Power BI Hesabatının Strukturu (`.pbix`)

1. **Ümumi Gəlir Analitikası:** Ümumi gəlir, ADR, ləğvetmə faizi, qonaq reytinqi, aylıq mövsümi dinamika, satış kanallarının gəlir payı, otaq kateqoriyaları, əlavə xidmətlər və top 6 bazar.
2. **Qonaq və Kanal Analitikası:** Loyallıq səviyyələri, seqment bölgüsü (71.0% İstirahət, 29.0% Korporativ), yaş qrupları, kanallar üzrə ləğvetmə riski və ödəniş üsulları.
3. **Əməliyyat və Qiymət Analitikası:** 2024–2026 illik gəlir müqayisəsi, rezervasiya statusları (81.5% tamamlanma), mövsümlər üzrə ADR dəyişimi, həftənin günləri üzrə yüklənmə və otaq kateqoriyaları üzrə qonaq reytinqləri.

---

## 🔍 Əsas Analitik Nəticələr
* **Mövsümi Piklər:** İyul (477 min AZN) və Avqust (515 min AZN) illik otaq gəlirinin **30%-ni**, Mart (352 min AZN) isə yaz mövsümünün pikini formalaşdırır.
* **Kanal Strategiyası:** Booking.com **34.5%** payla həcm lideridir, lakin Birbaşa Sayt (**23.2%**) 0% komissiya hesabına ən yüksək xalis marjanı gətirir.
* **Qonaq və Bazar Bölgüsü:** İstirahət seqmenti **71.0%**, Korporativ seqment **29.0%** paya malikdir; ən çox gəlir gətirən ölkələr Azərbaycan (1.18 mln AZN), Türkiyə (541 min AZN) və Rusiyadır (410 min AZN).
* **Xidmət Keyfiyyəti:** Bütün otaq kateqoriyalarında orta reytinq **4.30 / 5.0**-dan yuxarıdır; əlavə xidmət gəlirinin **62%-i** Restoran (195 min AZN) və Spa (163 min AZN) payına düşür.

---

## 📁 Repozitoriyanın Tərkibi

```text
hotel-management-analytics/
├── Hotel_Management_Analytics.pbix
└── README.md
```

---

## 🛠️ İstifadə Olunan Alətlər və Texnologiyalar
* **Verilənlərin Modelləşdirilməsi və BI:** Star Schema, Microsoft Excel, Power BI (`.pbix`, DAX, Fərdi Tema)
* **Analiz və Vizualizasiya:** Python (Pandas, NumPy, Matplotlib)

> *Qeyd: Məlumatlar tədris və portfolio məqsədilə simulyasiya edilmiş verilənlər əsasında hazırlanmışdır.*