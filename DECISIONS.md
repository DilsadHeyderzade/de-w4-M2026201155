# Qərar jurnalı — M2026201155

1. **Retry sayı və gecikmə:** 429/503 və şəbəkə xətalarında maksimum 5 təkrar cəhd seçildi. 429 üçün `Retry-After` başlığı əsas götürülür; digər hallarda eksponensial backoff və jitter tətbiq edilir. Sabit, qısa intervalı rədd etdim: eyni anda təkrar sorğular serveri yenidən yükləyə bilər.
2. **İdempotentlik:** SQLite cədvəlində `(sensor, day)` birləşik primary key və `ON CONFLICT DO UPDATE` seçildi. Sadəcə INSERT-i rədd etdim, çünki eyni günün təkrar işlənməsi duplicate və ya xəta yaradardı.
3. **Partisiyalama:** Bronze xam cavabları `bronze/YYYY-MM-DD/page_N.json`, silver/gold çıxışları isə gün üzrə fayllarda saxlanılır. Bütün datanı tək faylda saxlamağı rədd etdim: gün üzrə yenidən emal və audit çətinləşərdi.

**Qeyd:** Bu seçimlər kodun ilkin konfiqurasiyasıdır. Faktiki xəta tezliyi, sorğu sayı və performans nəticələri yalnız öz API run logundan sonra REPORT.md-yə yazılmalıdır.
