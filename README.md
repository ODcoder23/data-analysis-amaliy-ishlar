# Data Analysis: amaliy ishlar

**Talaba:** Abdurahmon Odilbekov · **Guruh:** AT_1-24 · **Kurs:** Data Analysis (TIU)

Bu repoda kurs davomida berilgan amaliy topshiriqlar, oraliq nazorat va yakuniy ish yechimlari jamlangan.
Topshiriq shablonlari va datasetlar o'qituvchining
[`sarvarbek-zafar/TIU_data_analysis`](https://github.com/sarvarbek-zafar/TIU_data_analysis) repozitoriysidan olingan.
Bo'sh kataklar to'ldirilgan va har bir bo'lim oxiriga yozma javoblar qo'shilgan.
1–4-amaliyotlar uchun shablon berilmagan: ular ma'ruza slaydlaridagi uy vazifalari asosida yozilgan.

## Ishlar ro'yxati

| Papka | Notebook | Mavzu | Asosiy natija |
|---|---|---|---|
| [`amaliyot-01-kirish`](amaliyot-01-kirish) | `kirish_uy_vazifasi.ipynb` | Data analysis'ga kirish, Git/GitHub, ish muhiti, ma'lumot turlari | Git sozlamalari va `.gitignore` notebook ichida tekshirildi, aniq versiyalar `requirements-freeze.txt` ga saqlandi. Kuzatuv: Yandex Go'dagi dinamik narx — buyruvchi (prescriptive) tahlilga misol |
| [`amaliyot-02-numpy`](amaliyot-02-numpy) | `numpy_uy_vazifasi.ipynb` | NumPy: `axis`, boolean filtrlash, tasodifiy sayr | 10 × 5 ballarning 56% i 60 dan past, ular 60 ga ko'tarilsa o'rtacha +18.1 ga oshadi. 1000 ta sayrning 52.7% i ±25 ga yetdi, Markov zanjiri bo'yicha aniq ehtimollik 0.5255 |
| [`amaliyot-03-pandas`](amaliyot-03-pandas) | `pandas_uy_vazifasi.ipynb` | Series/DataFrame, `loc`/`iloc`, filtrlash, `rename`/`drop`/`sort_values` | 17 ta manga va manhwa seriyasidan jadval. Hisoblangan `yiliga_bob` ustuni haftalik (yiliga ~45–50 bob) va oylik (~12 bob) jurnallarni ajratdi |
| [`amaliyot-04-yuklash`](amaliyot-04-yuklash) | `yuklash_uy_vazifasi.ipynb` | CSV, Excel, JSON, Parquet, API, SQLite, `chunksize` | Parquet CSV dan ~5 barobar kichik va tiplarni saqlaydi. Markaziy bank API'sidan eng qimmat 5 valyuta `utf-8-sig` CSV ga saqlandi. 600 ming qatorli faylda `usecols` + `dtype` xotirani 143 MB dan 2.9 MB ga tushirdi |
| [`amaliyot-05-tozalash`](amaliyot-05-tozalash) | `tozalash_uy_vazifasi.ipynb` | Ma'lumotlarni tozalash (5-ma'ruza uy vazifasi) | O'zim yaratgan 36 qatorli "buzilgan" sport zali bazasi 34 ta toza yozuvga keltirildi, 6 ta konsistentlik qoidasi tekshirildi. Kafe datasetida (10 000 qator) `"Noma'lum"` matni bilan yashirilgan bo'shliqlar topildi: `Joylashuv` da 39.6%, `Tolov_usuli` da 31.8% |
| [`amaliyot-06-birlashtirish`](amaliyot-06-birlashtirish) | `birlashtirish_mashqlar.ipynb` | `concat`, `merge`, `join`, `pivot_table`, `melt`/`stack` | Barcha avtomatik tekshiruvlar "To'g'ri" |
| [`amaliyot-07-statistika`](amaliyot-07-statistika) | `statistik_detektiv.ipynb` | Markaziy tendensiya, tarqoqlik, Tukey qoidasi, korrelyatsiya | Barcha `assert` lar o'tdi. Muzqaymoq va cho'kish orasidagi r = 0.63 bog'liqlik aslida harorat orqali paydo bo'lishi ko'rsatildi |
| [`amaliyot-08-matplotlib`](amaliyot-08-matplotlib) | `matplotlib_grafiklar.ipynb` | Matplotlib: grafik turlari, subplotlar, annotatsiya | Barcha tekshiruvlar o'tdi. Kirish jurnalida yakshanba 01:00–04:00 dagi hujum topildi (xato ulushi ~90%, odatda ~5%) |
| [`amaliyot-10-groupby`](amaliyot-10-groupby) | `superstore_groupby_tahlili.ipynb` | `groupby`, `agg`, `transform`, `filter`, `pivot_table` (Superstore) | Avtomatik tekshiruv **90/90**. 30% va undan katta chegirmali 1 393 ta sotuv jami −135K $ zarar keltirgan |
| [`amaliyot-10-seaborn`](amaliyot-10-seaborn) | `seaborn_odatlar_tahlili.ipynb` | Seaborn: taqsimot, kategoriya, regressiya, heatmap | Barcha tekshiruvlar o'tdi. Imtihon bali bilan eng kuchli bog'liq odat — o'qish soati (r = 0.83) |
| [`amaliyot-11-vaqt-qatorlari`](amaliyot-11-vaqt-qatorlari) | `melburn_harorat_tahlili.ipynb` | `resample`, `rolling`, `shift`, dekompozitsiya, ACF | 10 yillik Melburn harorati: kuchli yillik mavsum (fevral 15.4 °C, iyul 6.7 °C), aniq trend yo'q |
| [`oraliq-nazorat`](oraliq-nazorat) | `oraliq_nazorat.ipynb` | NumPy va pandas (1–6 mavzular), 40 ta topshiriq | Talaba ID 7 (8-variant): **100/100**, natija `natija_7.json` da |
| [`yakuniy-ish`](yakuniy-ish) | `talabalar_hayoti_tahlili.ipynb` | To'liq tahlil: yuklash → tozalash → profil → guruhlash → hisobot | 4 464 talaba ma'lumoti. Tozalangan jadval va profil fayllari saqlandi, yakuniy hisobot notebook oxirida |

## Ishga tushirish

### Google Colab
1. Notebookni Colab'da oching.
2. Shu papkadagi CSV va `.py` fayllarni **Files** bo'limiga yuklang.
3. `Runtime → Run all`.

### Lokal kompyuterda
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
jupyter notebook
```
Har bir notebook o'z papkasidagi fayllarni nisbiy yo'l bilan o'qiydi, shuning uchun uni o'sha papkadan oching.
`amaliyot-04-yuklash` Markaziy bank API'siga internet orqali murojaat qiladi. Internet bo'lmasa, saqlangan `cbu_kurslar_xom.json` dan foydalanadi.

## Oraliq nazorat haqida
`oraliq_nazorat.ipynb` dagi ma'lumotlar talaba ID raqamiga qarab yaratiladi.
Notebook `TALABA_ID = 7` (8-variant) bilan ishga tushirilgan. 40 ta topshiriqning hammasi to'g'ri: **100/100**.
`tekshirish.py` ning `natija()` funksiyasi yozgan natija `natija_7.json` faylida saqlangan.

## Texnologiyalar
Python 3.12 · pandas 2.3 · NumPy · Matplotlib · Seaborn · SciPy · statsmodels · PyArrow · openpyxl · requests · Jupyter
