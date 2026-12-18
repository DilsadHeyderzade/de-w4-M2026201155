# Week 4 — Fərdi API pipeline

**Tələbə ID:** M2026201155  
**DAG:** `week4_M2026201155`  
**Dövr:** 2026-11-01 — 2026-11-07

## Nəticələr

Bu bölmə `logs/pipeline.log` faylındakı real icra nəticələri əsasında doldurulmalıdır. Pipeline hələ tələbənin kompüterində API serverinə qoşularaq icra edilmədiyi üçün burada rəqəmlər uydurulmayıb.

| Göstərici | Logdan götürüləcək nəticə |
|---|---:|
| Ümumi HTTP sorğuları | İcra sonrası doldur |
| 429 cavabları | İcra sonrası doldur |
| 503 cavabları | İcra sonrası doldur |
| Təkrar cəhdlər | İcra sonrası doldur |
| Ən uzun gözləmə (saniyə) | İcra sonrası doldur |
| PM2.5 həddini ən çox aşan sensor/gün | SQLite gold nəticəsindən doldur |

## Yoxlama

Eyni gün iki dəfə işlədildikdə `gold/metrics.sqlite` cədvəlindəki sətir sayı dəyişməməlidir. `load_complete` log sətrində `count_before` və `count_after` müqayisə edilməlidir.

## Alətlərdən öyrəndiklərim

- `curl -i` status kodunu və `Retry-After` başlığını birlikdə göstərir.
- `jq` JSON cavabının `items` sahəsini terminalda rahat yoxlamağa imkan verir.
- `airflow dags test` UI açmadan DAG icrasındakı xətaları tapmağa kömək edir.
