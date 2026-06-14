# HR Dataset Dashboard

Excel-də hazırladığım ilk data analitika layihəsidir. Müəllimimizin paylaşdığı HR datasetini götürüb, Excel-də təmizlədim, pivot cədvəllər qurdum və interaktiv dashboard yaratdım.

---

## Dataset

145 işçinin məlumatı. 10 sütun: departament, ad-soyad, cins, doğum tarixi, işə giriş tarixi, işdən çıxış tarixi, çalışma tipi, maaş, təhsil, iş stajı.

Tarix sütunları Excel-ə düzgün idxal olunmuşdu — `datetime` formatında gəldi, serial nömrə problemi olmadı.

---

## Nə etdim

**1. Dataya baxdım**  
Əvvəlcə sütunları, dəyər növlərini anladım. Boş xana yox idi. Maaş sütununda 2511–8716 AZN aralığı var — bir neçə yüksək dəyər Satış departamentindən gəlirdi, onu yadda saxladım.

**2. Pivot cədvəllər qurdum**  
Hər analiz üçün ayrı sheet açdım:
- Çalışma tipi: 97 full time, 48 part time
- Cins: 82 qadın, 63 kişi
- Təhsil: 84 orta, 61 ali
- Staj: 56 nəfərin stajı yox, 60 nəfərin 1 il, 29 nəfərin 2 il
- Departament üzrə: İstehsalat 114 nəfərlə ən böyük departament
- İllər üzrə işçi qəbulu: 2005-dən 2019-a qədər
- Ortalama maaş: 3593 AZN

**3. Dashboard yaratdım**  
6 qrafiki bir yerdə topladım. Departament, cins, çalışma tipi və təhsil üçün slicer əlavə etdim ki, hamısı eyni vaxtda filtrlənsin.

---

## Dashboard

![Dashboard](dashboard_screenshot.png)

---

## Nə gördüm

İstehsalat departamenti 114 nəfərlə bütün heyətin 79%-ini təşkil edir. Bu o deməkdir ki, ümumi statistikaya baxanda faktiki olaraq İstehsalatın rəqəmlərini görürük. Bunu başa düşdükdən sonra digər departamentlərə ayrıca baxmaq lazım gəldiyini anladım — slicer bunun üçün kömək etdi.

İş stajı bölgüsündə maraqlı bir şey var: 56 nəfərin heç stajı yoxdur, 60 nəfərin 1 illik stajı var, yalnız 29 nəfərin 2 il. Dataset yalnız 0–2 il aralığını əhatə edir — daha uzun stajlı işçi dataseti görünmür. Bu ya datasetdəki çərçivədir, ya da şirkətin kadr dövriyyəsi yüksəkdir.

Maaş aralığı (2511–8716) geniş görünür. Ən yüksək maaşlar Satış departamentindədir — Celine Rosendahl 8716 AZN ilə birinci yerə çıxdı. Bu HR üçün maaş siyasəti müzakirəsinə başlamaq üçün bəlkə bir məlumatdır.

---

## Nə əskikdir

- Tarix sütunlarından işçinin neçə il işlədiyini hesablamadım — gələcəkdə `İşdən çıxış tarixi - İşə giriş tarixi` ilə bu mümkündür
- Maaş ilə təhsil/staj arasında əlaqəyə baxmadım
- Python ilə eyni analizləri yenidən etmək istəyirəm

---

## Alətlər

Microsoft Excel — Pivot Table, Charts, Slicers, Dashboard
