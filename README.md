# Data Analysis: amaliy ishlar

**Talaba:** ____________ · **Guruh:** ____________ · **Kurs:** Data Analysis (TIU)

Bu repoda kurs davomida berilgan amaliy topshiriqlar, oraliq nazorat va yakuniy ish yechimlari jamlangan.
Topshiriq shablonlari va datasetlar o'qituvchining
[`sarvarbek-zafar/TIU_data_analysis`](https://github.com/sarvarbek-zafar/TIU_data_analysis) repozitoriysidan olingan.
Bo'sh kataklar to'ldirilgan va har bir bo'lim oxiriga yozma javoblar qo'shilgan.

## Ishlar ro'yxati

| Papka | Notebook | Mavzu | Asosiy natija |
|---|---|---|---|
| [`amaliyot-05-tozalash`](amaliyot-05-tozalash) | `tozalash_uy_vazifasi.ipynb` | Ma'lumotlarni tozalash (5-ma'ruza uy vazifasi) | O'zim yaratgan 36 qatorli "buzilgan" sport zali bazasi 34 ta toza yozuvga keltirildi, 6 ta konsistentlik qoidasi tekshirildi. Kafe datasetida (10 000 qator) `"Noma'lum"` matni bilan yashirilgan bo'shliqlar topildi: `Joylashuv` da 39.6%, `Tolov_usuli` da 31.8% |
| [`amaliyot-06-birlashtirish`](amaliyot-06-birlashtirish) | `birlashtirish_mashqlar.ipynb` | `concat`, `merge`, `join`, `pivot_table`, `melt`/`stack` | Barcha avtomatik tekshiruvlar "To'g'ri" |
| [`amaliyot-07-statistika`](amaliyot-07-statistika) | `statistik_detektiv.ipynb` | Markaziy tendensiya, tarqoqlik, Tukey qoidasi, korrelyatsiya | Barcha `assert` lar o'tdi. Muzqaymoq va cho'kish orasidagi r = 0.63 bog'liqlik aslida harorat orqali paydo bo'lishi ko'rsatildi |
| [`amaliyot-08-matplotlib`](amaliyot-08-matplotlib) | `matplotlib_grafiklar.ipynb` | Matplotlib: grafik turlari, subplotlar, annotatsiya | Barcha tekshiruvlar o'tdi. Kirish jurnalida yakshanba 01:00–04:00 dagi hujum topildi (xato ulushi ~90%, odatda ~5%) |
| [`amaliyot-10-groupby`](amaliyot-10-groupby) | `superstore_groupby_tahlili.ipynb` | `groupby`, `agg`, `transform`, `filter`, `pivot_table` (Superstore) | Avtomatik tekshiruv **90/90**. 30% va undan katta chegirmali 1 393 ta sotuv jami −135K $ zarar keltirgan |
| [`amaliyot-10-seaborn`](amaliyot-10-seaborn) | `seaborn_odatlar_tahlili.ipynb` | Seaborn: taqsimot, kategoriya, regressiya, heatmap | Barcha tekshiruvlar o'tdi. Imtihon bali bilan eng kuchli bog'liq odat — o'qish soati (r = 0.83) |
| [`amaliyot-11-vaqt-qatorlari`](amaliyot-11-vaqt-qatorlari) | `melburn_harorat_tahlili.ipynb` | `resample`, `rolling`, `shift`, dekompozitsiya, ACF | 10 yillik Melburn harorati: kuchli yillik mavsum (fevral 15.4 °C, iyul 6.7 °C), aniq trend yo'q |
| [`oraliq-nazorat`](oraliq-nazorat) | `oraliq_nazorat.ipynb` | NumPy va pandas (1–6 mavzular), 40 ta topshiriq | Yechimlar ID raqamga bog'liq emas: 30 ta variantning hammasida **100/100** bilan tekshirilgan |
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

## Oraliq nazorat haqida
`oraliq_nazorat.ipynb` dagi ma'lumotlar talaba ID raqamiga qarab yaratiladi.
Shuning uchun notebook **bajarilmagan** holda saqlangan va 1-katakda `TALABA_ID = 0` turibdi.
Topshirishdan oldin:
1. `TALABA_ID` ga o'z raqamingizni yozing.
2. `Run all` qiling.
3. `natija()` chiqargan ball va `natija_<ID>.json` faylini tekshiring.

## Texnologiyalar
Python 3.12 · pandas 2.3 · NumPy · Matplotlib · Seaborn · SciPy · statsmodels · Jupyter
