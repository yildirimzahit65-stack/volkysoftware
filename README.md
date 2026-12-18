# Kış Kalkanı — Bitlis AKOM Karar Destek Sistemi

Kış Kalkanı, Bitlis yerleşim ve yol ağını SQLite'ta tutar; saatlik hava verisi ve yol özellikleriyle risk hesaplar, hastaneye güvenli rotayı bulur. Sayısal kararlar deterministik çekirdek motorunda hesaplanır. Proje Modül 1–3, S1, S3, S4 ve S5 kapsamını içerir.

## Mimari

- `cekirdek/`: Kimlik doğrulamalı FastAPI çekirdek servisi; veri, risk, rota ve S1 operasyon uçları.
- `ajan/`: Doğal dil sorusunu yerleşim/saat/araç bilgisine dönüştürür ve sonucu HTTP üzerinden çekirdekten alır.
- `app.py`: Compose içindeki harita arayüzü ve tek süreçli yerel geliştirme uyumluluğu.
- `cekirdek/validation.py`: Kirli yerleşim/yol verisini çökmeden doğrular ve kayıt bazında sorun döndürür.
- `tests/`: `unittest` tabanlı risk, rota, S1, S4, içe aktarma ve servis testleri.

## Hızlı başlatma

Docker ve Docker Compose v2 kurulu olmalıdır:

```bash
docker compose up --build
```

- Harita arayüzü: `http://localhost:8080`
- Çekirdek API: `http://localhost:8000`
- Ajan API: `http://localhost:8001`
- Çekirdek/ajan sağlık ucu: `/health`
- Dashboard sağlık ucu: `http://localhost:8080/health`
- Çekirdek Swagger: `http://localhost:8000/docs`
- Ajan Swagger: `http://localhost:8001/docs`

Geliştirme anahtarı varsayılan olarak `dev-local-kiskalkani` değeridir. Farklı anahtar kullanmak için `.env` dosyasına `CORE_API_KEY=...` ekleyin. Üretimde bu varsayılanı mutlaka değiştirin. Çekirdeğin `/health` dışındaki API uçları `X-API-Key` ister; ajan anahtarı servise kendisi gönderir.

### Servisleri Docker olmadan çalıştırma

Python 3.12 önerilir. Git Bash'te proje kökünde bağımlılıkları yükleyin:

```bash
python -m pip install -r requirements.txt
```

Git Bash — ilk terminal:

```bash
CORE_API_KEY=dev-local-kiskalkani KIS_KALKANI_DB=./kis_kalkani.db python -m uvicorn cekirdek.main:app --port 8000
```

Git Bash — ikinci terminal:

```bash
CORE_URL=http://127.0.0.1:8000 CORE_API_KEY=dev-local-kiskalkani python -m uvicorn ajan.main:app --port 8001
```

PowerShell kullanıyorsanız ilk terminalde:

```powershell
$env:CORE_API_KEY = "dev-local-kiskalkani"
$env:KIS_KALKANI_DB = "./kis_kalkani.db"
python -m uvicorn cekirdek.main:app --port 8000
```

İkinci PowerShell terminalinde:

```powershell
$env:CORE_URL = "http://127.0.0.1:8000"
$env:CORE_API_KEY = "dev-local-kiskalkani"
python -m uvicorn ajan.main:app --port 8001
```

Compose arayüzü 8080 portunda çalıştırır. Arayüzü ayrıca yerel çalıştırmak isterseniz proje kökünde `python -m uvicorn app:app --port 8080` komutunu kullanın. Docker arayüzü ile çekirdek aynı SQLite volume'unu paylaşır.

## API örnekleri

Çekirdek API çağrılarında `X-API-Key: dev-local-kiskalkani` başlığı gerekir.

- `GET /health` — Servis sağlık kontrolü (anahtar gerekmez)
- `GET /hava?ilce=Hizan&saat=05`
- `GET /api/risk?saat=05`
- `GET /api/yerlesimler?ilce=Mutki&sort_by=nufus&order=desc`
- `GET /api/yerlesimler/K06` — Yerleşim, bağlı yollar ve komşular
- `GET /api/yollar?durum=riskli&tip=toprak&hava_bolgesi=Hizan`
- `PATCH /api/yollar/Y01/durum` — `durum`, `kim`, `gerekce`; geçmişe kaydeder
- `GET /api/gecmis?yol_id=Y01`
- `GET /api/analiz/hastane-erisim`
- `GET /api/analiz/rota/K06?arac=4x4&saat=07`
- `GET /api/karar/K06?saat=10&arac=4x4` — Ajanın kullandığı motor kararı
- `POST /api/operasyon/s1-kapatma-uygula`
- `POST /api/operasyon/s1-sifirla`
- `POST /api/veri/dogrula` — `{ "yerlesimler": {...}, "yollar": [...] }` gövdesini güvenli biçimde doğrular
- `GET /api/veri/import-raporu` — Başlangıç içe aktarımında atlanan bozuk kayıtlar

Ajan sorusu:

```json
{"soru":"Saat 10:00'da Taşlıyamaç'tan ambulans çıkarsa hangi hastaneye gider, hangi yoldan?"}
```

`POST http://localhost:8001/soru` veya `/api/ajan/soru` uçları `soru`, `cevap`, `rota`, `gerekce`, `hava_verisi` alanlarını döndürür. Bilinmeyen yerleşim varsayılan bir köye çevrilmez; 422 döner. Çekirdek erişilemezse aynı yer/saat/araç sorgusunun son başarılı yanıtı `hava_verisi: "son_bilinen"` olarak işaretlenir; önbellek yoksa 503 döner.

## Kurallar

- Yol riski: tip + kar + rüzgâr + rakım + buzlanma; puan `0–2 açık`, `3–4 riskli`, `5+ kapalı`.
- S4 gece: `22:00` dahil, `06:00` hariç ve rakım `>=1800 m` ise `+1`.
- S4 çamur: toprak yol ve sıcaklık `>0 °C` ise `+1`.
- Standart araç yalnızca açık yolu kullanır. 4x4 açık/riskli yolu kullanır; riskli yolda maliyet `1.5 × uzunluk` olur.
- Manuel kapalı durum hava hesabını geçersiz kılar; manuel riskli durum yolu en az riskli yapar.
- S1 listesi `S1_kapatma_listesi.json` içindedir; riskli yollar erişilebilir sayılır.

## Veri ve test

- `yerlesimler.json`: 7 merkez, 16 köy.
- `yollar.json`: 30 çift yönlü yol. JSON dosyası açılışta doğrulanır; geçersiz kayıtlar raporlanır ve veritabanına eklenmez.
- `hava.json`: 7 ilçe için saatlik hava verisi.
- `ornek_testler.json`: Modül 2 örnekleri; gece kuralı sonrası Y26 ve Y29 için nihai S4 skorları güncellendi.
- `S1_kapatma_listesi.json`: S1 kapsamında kapatılan yollar.

Testleri çalıştırın:

```bash
python -m unittest discover -s tests -v
```

GitHub Actions iş akışı her `push` ve `pull_request` üzerinde bu komutu çalıştırır. İş akışı kodu eklidir; GitHub'daki sonucun görünmesi için değişikliklerin depoya push edilmesi gerekir.

## İster durumu

- Modül 1: veri/SQLite, filtreleme, harita, denetim geçmişi, yerleşim detayı, REST hata kodları ve README mevcut.
- S1: kapatma listesi uygulanır; izole köy ve nüfus hesaplanır.
- Modül 2: hava, risk, rota ve saatli harita mevcut; testler `tests/` altında.
- S3: risk fonksiyonu düzeltilmiş eşiklerle çalışır.
- S4: gece ve çamur kuralları risk puanına dahil.
- S5: içe aktarma doğrulaması bozuk kayıtları ID/kod/açıklamayla raporlar; geçerli kayıtları kaydetmeye devam eder.
- Modül 3: ayrı çekirdek/ajan servisleri, paylaşılan anahtar, health uçları, adım logları ve aynı-sorgu son bilinen yanıtı mevcut.
- Git dal/PR adımları ekip tarafından GitHub üzerinde tamamlanmalıdır; yerel klasör tek başına PR geçmişi oluşturmaz.
