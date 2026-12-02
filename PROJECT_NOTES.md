# CBE Thermal Comfort Tool — Proje Notları

## 1. Proje Özeti

- **Orijinal araç:** https://comfort.cbe.berkeley.edu (UC Berkeley, Center for the Built Environment)
- **Kaynak kod:** https://github.com/CenterForTheBuiltEnvironment/comfort_tool (GNU GPL v2)
- **Ne yapıyor:** ASHRAE-55 / EN-16798 / ISO 7730 standartlarına göre termal konfor hesaplamaları (PMV, PPD, SET, Adaptive Comfort).
- **Teknoloji:** Python (Flask) backend + `pythermalcomfort` kütüphanesi (hesaplama motoru) + statik HTML/JS arayüz.
- **Atıf:** Tartarini, F., Schiavon, S., Cheung, T., Hoyt, T., 2020. CBE Thermal Comfort Tool. SoftwareX 12, 100563.

Repo GPL v2 ile lisanslı olduğu için kod özgürce kullanılabilir/değiştirilebilir; dağıtımlarda LICENSE dosyası ve atıf korunmalı.

---

## 2. Yerelde Çalıştırma (Windows)

### Gereksinim
- Python **3.12** (Python 3.14 KULLANMA — aşağıdaki "Sorun 1"e bakın)

### Adımlar
```powershell
# 1) Zip dosyasını çıkart, klasöre gir
cd comfort_tool

# 2) Python 3.12 ile sanal ortam oluştur
py -3.12 -m venv venv

# 3) Etkinleştir
.\venv\Scripts\Activate.ps1

# Execution Policy hatası alırsan önce:
# Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# 4) Bağımlılıkları kur
pip install -r requirements.txt

# 5) Başlat
python comfort.py
```
Tarayıcıda aç: **http://localhost:8080**

Durdurmak için terminalde `Ctrl+C`.

---

## 3. Karşılaşılan Sorunlar ve Çözümleri

### Sorun 1: `Failed to build 'numba'` (yerel kurulum)
**Sebep:** Sistemde kurulu olan Python sürümü **3.14** idi — çok yeni bir sürüm olduğu için `numba`/`llvmlite` paketleri henüz bu sürüm için hazır paket (wheel) yayınlamamıştı. pip bu yüzden kaynaktan derlemeye çalıştı ve Windows'ta derleme araçları eksik olduğundan hata verdi.

**Çözüm:**
1. Python **3.12**'yi python.org'dan indirip kurduk (3.14'ü silmeden, yan yana durabiliyor).
2. Sanal ortamı özellikle 3.12 ile oluşturduk: `py -3.12 -m venv venv`
3. `pip install -r requirements.txt` bu sefer sorunsuz çalıştı çünkü 3.12 için hazır wheel'ler mevcuttu.

> Not: VPS/Docker tarafında bu sorun hiç çıkmadı çünkü `Dockerfile` zaten `python:3.12-slim` imajını kullanıyor.

### Sorun 2: Dokploy'da "Bad Gateway" → `gunicorn: command not found`
**Sebep:** Application oluşturulurken Build Type alanı varsayılan olarak **Nixpacks** (otomatik algılama) kalmıştı. Nixpacks, repodaki gerçek `Dockerfile`'ı görmezden gelip kendi ortamını kurdu; bu ortamda `requirements.txt`'teki `gunicorn` paketi PATH'e doğru şekilde yerleşmedi. Sonuç olarak container başlarken `gunicorn: command not found` hatasıyla çöktü, Traefik de arkada çalışan bir servis bulamadığı için tarayıcıya "Bad Gateway" (502) döndü.

**Çözüm:**
1. Application → **General** sekmesi → **Build Type** → açıkça **Dockerfile** seçildi (Nixpacks/Auto Detect yerine).
2. Dockerfile Path boş bırakıldı (repo kökündeki `Dockerfile` otomatik kullanılıyor).
3. **Deploy** ile yeniden build tetiklendi.
4. Build loglarında bu sefer gerçek Docker adımları göründü (`Step 1/7 : FROM python:3.12-slim` vb.), build başarıyla tamamlandı ve site ayağa kalktı.

**Genel ders:** Bir repoda `Dockerfile` varsa ve PaaS/Dokploy türü bir araç kullanıyorsan, Build Type'ı **mutlaka elle "Dockerfile" olarak seçmek** gerekiyor — otomatik algılama bazen yanlış build yöntemini (Nixpacks, Buildpacks) seçebiliyor.

---

## 4. GitHub'a Fork

1. https://github.com/CenterForTheBuiltEnvironment/comfort_tool → sağ üstten **Fork**.
2. Kendi hesabında `github.com/oounver/comfort_tool` oluştu.
3. LICENSE (GPL v2) ve README'deki atıf korunuyor (silinmedi).
4. Yerelde düzenlemek istersen: `git clone` → değişiklik → `git push` (Dokploy Auto Deploy açıksa otomatik yeniden deploy olur).

---

## 5. Dokploy ile VPS'e Deployment (Final, Çalışan Yöntem)

Repo **public** olduğu için GitHub App/OAuth bağlamaya gerek kalmadı — doğrudan repo URL'siyle bağlandı.

| Adım | Ayar |
|---|---|
| Proje | Projects → Create Project → içine Create Service → Application |
| Source | **Git** (GitHub App değil) |
| HTTPS URL | `https://github.com/oounver/comfort_tool.git` |
| Branch | `master` |
| **Build Type** | **Dockerfile** ← kritik ayar, bkz. Sorun 2 |
| Dockerfile Path | boş (repo kökü) |
| Environment | `PORT=8080` |
| Domains → Container Port | `8080` (PORT ile aynı olmalı) |
| Domains → Domain | kendi custom domain'in (DNS A kaydı VPS IP'sine yönlendirilmiş) |
| Domains → HTTPS | açık (Let's Encrypt otomatik) |

Deploy sonrası **Deployments** sekmesinden build loglarını, **Logs** sekmesinden çalışma zamanı loglarını takip edilebiliyor. **Auto Deploy** açılırsa GitHub fork'una her push'ta otomatik yeniden deploy tetikleniyor (webhook GitHub repo ayarlarına eklenerek).

### Google Cloud deploy iş akışı kaldırıldı
Orijinal repodaki `.github/workflows/deploy.yml`, `master`'a her push'ta CBE'nin Google Cloud Run projesine deploy etmeye çalışıyordu. Fork'ta GCP anahtarları olmadığı için her seferinde başarısız oluyordu ve bize gerekmiyor (deploy yalnızca Dokploy ile). Bu yüzden dosya fork'tan silindi. Upstream'den merge yaparken geri gelirse tekrar silinmeli.

---

## 6. Faydalı Linkler

- Orijinal araç: https://comfort.cbe.berkeley.edu
- Kaynak kod (orijinal): https://github.com/CenterForTheBuiltEnvironment/comfort_tool
- Dokümantasyon: https://center-for-the-built-environment.gitbook.io/thermal-comfort-tool/
- Dokploy dokümantasyonu: https://docs.dokploy.com
