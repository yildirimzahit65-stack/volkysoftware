# Kış Kalkanı v3.0 — Bitlis AKOM Kriz & Operasyon Merkezi

Bitlis ili ve ilçelerindeki köy/merkez yerleşimlerinin yol durumlarını, saatlik hava verisine bağlı risk skorlarını, hastane erişim analizlerini, fırtına senaryolarını (**S1**, **S4**) ve doğal dil tabanlı karar ajanını (**Modül 3**) tek bir FastAPI uygulamasında birleştiren afet koordinasyon sistemidir.

## Özellikler

- **İnteraktif Harita (Leaflet + OpenStreetMap):** Koyu/açık harita temaları, yol durum renklendirmesi (`acik`, `riskli`, `kapali`), OSRM tabanlı gerçek yol çizimi (düz çizgi fallback destekli).
- **Veri ve Durum Yönetimi (Modül 1):** SQLite (`kis_kalkani.db`) üzerinde yerleşim, yol ve değişiklik geçmişi (Audit Log) yönetimi; filtreleme, sıralama ve `400`/`404` hata kontrolü.
- **Hava, Risk Motoru ve Rota (Modül 2 & S4):** `hava.json` üzerinden saatlik kar, rüzgar, sıcaklık, tip, rakım, **S4 gece kuralı** (`22:00–06:00` ve rakım $\ge 1800\text{ m}$ için $+1$) ve **S4 çamur kuralı** (toprak yol ve sıcaklık $> 0^\circ\text{C}$ için $+1$) hesaplamaları; `standart` ve `4x4` ambulans için Dijkstra tabanlı en kısa hastane rotası.
- **Karar Ajanı (Modül 3):** Doğal dildeki Türkçe soruları çözümleyip çekirdek risk/rota motorunu çağıran, adım adım loglama yapan ve hava verisi alınamadığında çökmeden `"son_bilinen"` veriye düşen `/soru` ve `/api/ajan/soru` uç noktaları.

## Kurulum ve Çalıştırma

### Gereksinimler
- Python 3.9+
- Bağımlılıklar: `fastapi`, `uvicorn`, `pydantic`

### Kurulum
```bash
pip install fastapi uvicorn pydantic
```

### Çalıştırma
Proje ana klasöründe aşağıdaki komutu çalıştırın:

```bash
python -m uvicorn app:app --reload --port 8000
```

Uygulama çalıştıktan sonra tarayıcıda aşağıdaki adresleri açabilirsiniz:
- **Web Arayüzü:** `http://127.0.0.1:8000`
- **API Dokümantasyonu (Swagger):** `http://127.0.0.1:8000/docs`
- **Sağlık Kontrolü:** `http://127.0.0.1:8000/health`

## Dosya Yapısı

| Dosya | Açıklama |
| :--- | :--- |
| `app.py` | FastAPI backend, SQLite veritabanı yönetimi, Modül 2 risk/rota motoru, S4 kuralları, Modül 3 karar ajanı ve web arayüzü |
| `yerlesimler.json` | Bitlis ilçe merkezleri ve köylerin koordinat, rakım, nüfus ve hastane bilgileri |
| `yollar.json` | Yolların başlangıç/bitiş noktaları, uzunluk, tip, rakım, hava bölgesi ve başlangıç durum bilgileri |
| `hava.json` | İlçelere göre saatlik kar, rüzgar ve sıcaklık verileri |
| `S1_kapatma_listesi.json` | S1 fırtına uyarısı kapsamında kapatılan yollar listesi |
| `ornek_testler.json` | Risk skoru ve rota doğrulama test örnekleri |
| `kis_kalkani.db` | Uygulama ilk çalıştırıldığında otomatik oluşturulan SQLite veritabanı |

## API Uç Noktaları

- `GET /health` — Servis sağlık kontrolü (`{"status": "ok", "service": "kis-kalkani"}`)
- `GET /hava?ilce=...&saat=...` — Belirtilen ilçe ve saat için hava verisi
- `GET /api/risk?saat=...` — Tüm yolların belirtilen saate göre risk skoru ve durumu
- `GET /api/yerlesimler` — Yerleşimleri listeler (`ilce`, `sort_by`, `order`)
- `GET /api/yerlesimler/{yerlesim_id}` — Yerleşim detayı, bağlı yollar ve komşular
- `GET /api/yollar` — Yolları listeler (`durum`, `tip`, `hava_bolgesi`)
- `PATCH /api/yollar/{yol_id}/durum` — Yol durumunu günceller ve geçmişe kaydeder
- `GET /api/gecmis` — Yol durumu değişiklik kayıtlarını (audit log) listeler
- `GET /api/analiz/hastane-erisim` — İzole köyler, toplam izole nüfus ve kritik yol analizi
- `GET /api/analiz/rota/{yerlesim_id}?arac=4x4&saat=10` — En kısa hastane rotası (Dijkstra)
- `POST /api/operasyon/s1-kapatma-uygula` — `S1_kapatma_listesi.json` kapanışlarını uygular
- `POST /api/operasyon/s1-sifirla` — Yol durumlarını `yollar.json` varsayılanına sıfırlar
- `POST /soru` ve `POST /api/ajan/soru` — Doğal dil karar ajanı (JSON: `soru` → `cevap`, `rota`, `gerekce`, `hava_verisi`)

## S1 ve S4 Senaryo Özeti

- **S1 — Fırtına Uyarısı:** Kapatılan yollar `Y08`, `Y11`, `Y14`, `Y19`, `Y20`, `Y22`, `Y27` (`Y12` ile toplam 8 kapalı yol). İzole köyler: `K03` (180), `K04` (95), `K05` (520), `K08` (120) — toplam **915** nüfus.
- **S4 — Valilik Kararı Kuralları:** `app.py` içinde `hesapla_yol_riski()` fonksiyonuna eklendi:
  - Gece kuralı (`22:00` dahil, `06:00` hariç, rakım $\ge 1800\text{ m}$ → $+1$ puan)
  - Çamur kuralı (`toprak` yol, sıcaklık $> 0^\circ\text{C}$ → $+1$ puan)

---

## İster Takip Tablosu

| İster | Açıklama | Dosya / Uç Nokta | Durum |
| :--- | :--- | :--- | :--- |
| **1.1** | Yerleşim ve yol verilerinin SQLite veritabanına aktarılması ve listelenmesi | `app.py` (`init_db_and_seed`, `GET /api/yerlesimler`, `GET /api/yollar`), `yerlesimler.json`, `yollar.json`, `kis_kalkani.db` | Tamamlandı |
| **1.2** | Yerleşim detayı, bağlı yollar ve komşu yerleşimler | `app.py` (`GET /api/yerlesimler/{yerlesim_id}`) | Tamamlandı |
| **1.3** | Yol durumu güncelleme (`PATCH`) ve değişiklik geçmişi (Audit Log) | `app.py` (`PATCH /api/yollar/{yol_id}/durum`, `GET /api/gecmis`) | Tamamlandı |
| **1.4** | Hata yönetimi (`400 Bad Request` / `404 Not Found`) | `app.py` (durum doğrulama ve kayıt kontrolü) | Tamamlandı |
| **1.5** | İnteraktif harita, izole köy ve S1 senaryo arayüzü | `app.py` (`GET /`, `GET /api/analiz/hastane-erisim`, `POST /api/operasyon/s1-kapatma-uygula`, `POST /api/operasyon/s1-sifirla`) | Tamamlandı |
| **2.1** | Saatlik hava verisi okuma ve sorgulama | `app.py` (`get_hava_verisi`, `GET /hava`), `hava.json` | Tamamlandı |
| **2.2** | Yol risk skoru ve durum hesaplama motoru (tip, kar, rüzgar, rakım, buzlanma + S4 gece/çamur kuralları) | `app.py` (`hesapla_yol_riski`, `hesapla_tum_yol_riskleri`, `GET /api/risk`) | Tamamlandı |
| **2.3** | Araç tipine (`standart` / `4x4`) ve risk durumuna göre en kısa hastane rotası (Dijkstra) | `app.py` (`hesapla_guvenli_rota`, `GET /api/analiz/rota/{yerlesim_id}`) | Tamamlandı |
| **2.4** | Manuel yol kapatma/riskli durumlarının risk motoruyla birleştirilmesi | `app.py` (`_son_manuel_durumlar`, `hesapla_yol_riski`) | Tamamlandı |
| **3.1** | En az iki ayrı servis (`cekirdek/` ve `ajan/`) ve servisler arası paylaşılan anahtar | `app.py` (`_dogrula_anahtar`, `CORE_API_KEY` eklendi ancak ayrı iki servis/klasör olarak ayrılmadı) | yapılmadı |
| **3.2** | Ajanın doğal dil sorusunu çözümleyip çekirdek motoru çağırması ve JSON (`cevap`, `rota`, `gerekce`) dönmesi | `app.py` (`_soruyu_cozumle`, `_cekirdek_motor_calistir`, `POST /soru`, `POST /api/ajan/soru`) | Tamamlandı |
| **3.3** | Sayıları motorun hesaplaması (yapay zekanın uydurmaması) | `app.py` (`_cekirdek_motor_calistir` doğrudan `hesapla_tum_yol_riskleri` ve `hesapla_guvenli_rota` kullanır) | Tamamlandı |
| **3.4** | Her serviste `/health` ve ajanın adım adım loglanması; `docker compose up` ile tek komutta ayağa kalkma | `GET /health` ve `ajan_logger` (`app.py`) mevcut; `docker-compose.yml` ve `Dockerfile` yok | Kısmen yapılmadı (Docker yok) |
| **3.5** | Hava verisi alınamazsa çökmeden son bilinen veriyle cevap verme | `app.py` (`SON_BILINEN_AJAN_CEVAP`, `"hava_verisi": "son_bilinen"`) | Tamamlandı |