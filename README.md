# 😊😢 Persian Sentiment Analysis (Snappfood Comments)

تحلیل احساسات نظرات کاربران اسنپ‌فود با استفاده از پردازش زبان طبیعی فارسی

## 📌 درباره پروژه
این پروژه ۶۹,۴۸۰ نظر واقعی کاربران اسنپ‌فود را پردازش می‌کند تا احساس متن (رضایت یا عدم رضایت) را با استفاده از پردازش زبان طبیعی فارسی و یادگیری ماشین تشخیص دهد.

## 📊 دیتاست
- منبع: Snappfood Comments (Kaggle)
- تعداد نظرات: ۶۹,۴۸۰ (پس از پاکسازی)
- توزیع: ۵۰.۳٪ HAPPY | ۴۹.۷٪ SAD (تقریباً متوازن)

## 🛠 ابزارها
Python | Pandas | Hazm | Scikit-learn | Matplotlib | Seaborn

## 🔄 مراحل پیش‌پردازش متن فارسی
1. **نرمال‌سازی متن** با کتابخانه Hazm (یکسان‌سازی نیم‌فاصله، اصلاح فاصله‌گذاری)
2. **حذف کاراکترهای تکراری** (مثلاً «خفنههههه» → «خفنهه»)
3. **حذف کاراکترهای غیرفارسی و علائم نگارشی**
4. **برداری‌سازی متن با TF-IDF** (۵۰۰۰ ویژگی برتر)

## 🤖 مدل
Random Forest Classifier (۱۰۰ درخت تصمیم)

| معیار | مقدار |
|---|---|
| Accuracy | 0.849 |
| F1-Score (weighted) | 0.85 |
| Recall (SAD) | 0.90 |
| Recall (HAPPY) | 0.79 |

## 🔎 یافته‌های کلیدی
- نظرات منفی معمولاً **طولانی‌تر** از نظرات مثبت هستند — کاربران ناراضی بیشتر توضیح می‌دهند
- مدل در شناسایی نظرات منفی (SAD) دقیق‌تر از نظرات مثبت عمل می‌کند
- داده خام شامل **نویز برچسب‌گذاری** است (مثلاً نظراتی با متن منفی ولی برچسب HAPPY) — چالش رایج در داده‌های واقعی دنیای کاربران
- کلمات منفی‌ساز («نبود»، «نه») و کلمات احساسی («عالی»، «افتضاح») باید با احتیاط در پیش‌پردازش حفظ شوند

## 📈 نمودارها
- `plot1_distribution.png` — توزیع برچسب‌ها و طول نظرات
- `plot2_confusion_matrix.png` — ماتریس درهم‌ریختگی مدل

## 🚀 اجرا
```bash
pip install pandas scikit-learn hazm matplotlib seaborn
jupyter notebook sentiment_analysis.ipynb
```
**نکته:** فایل دیتاست باید جدا از Kaggle دانلود و در



## 🤗 مدل Fine-tuned (ParsBERT)

علاوه بر مدل پایه (TF-IDF + Random Forest)، نسخه‌ی fine-tune شده‌ی ParsBERT هم آموزش داده شد:

| مدل | Accuracy | F1-Score |
|---|---|---|
| TF-IDF + Random Forest (baseline) | 0.849 | 0.850 |
| **ParsBERT (fine-tuned)** | **0.866** | **0.860** |

مدل روی Hugging Face Hub منتشر شده و قابل استفاده‌ست:
👉 [Hannasph/parsbert-persian-sentiment](https://huggingface.co/Hannasph/parsbert-persian-sentiment)
