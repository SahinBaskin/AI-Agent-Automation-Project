# Installation Guide – AI Agent Automation Project

Bu doküman, AI Research Agent ve AI Job Tracker projelerinin başka bir bilgisayarda kurulması ve çalıştırılması için hazırlanmıştır.

## 1. Sistem Gereksinimleri

Kurulum için aşağıdaki bileşenler gereklidir:

- Windows 10 veya Windows 11
- Docker Desktop
- İnternet bağlantısı
- Google Gemini API erişimi
- Tavily API erişimi
- Gmail hesabı

## 2. Docker Desktop Kurulumu

1. Docker Desktop resmi internet sitesinden indirilir.
2. Kurulum tamamlanır.
3. Docker Desktop açılır.
4. Docker servislerinin çalışır durumda olduğu kontrol edilir.

Resmî bağlantı: https://www.docker.com/products/docker-desktop/

## 3. n8n Kurulumu

Windows PowerShell açılır ve aşağıdaki komut çalıştırılır:

```powershell
docker volume create n8n_data
```

Ardından n8n konteyneri başlatılır:

```powershell
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

n8n arayüzüne aşağıdaki adres üzerinden erişilir:

http://localhost:5678

**Not:** Bu konteyner daha önce oluşturulmuşsa yeniden `docker run` komutu çalıştırılmamalıdır. Mevcut konteyneri başlatmak için:

```powershell
docker start n8n
```

Konteynerin durumunu kontrol etmek için:

```powershell
docker ps
```

## 4. İş Akışlarının İçe Aktarılması

1. GitHub proje deposu açılır.
2. İlgili JSON dosyası bilgisayara indirilir.
3. n8n arayüzüne giriş yapılır.
4. Yeni iş akışı oluşturulur veya iş akışı menüsünden JSON içe aktarma seçeneği kullanılır.
5. İndirilen JSON dosyası seçilir.
6. İş akışı açıldıktan sonra gerekli bağlantılar yapılandırılır.

## 5. API ve Hesap Bağlantılarının Yapılandırılması

### 5.1 Google Gemini

1. Google AI Studio üzerinden API anahtarı oluşturulur.
2. n8n içerisinde Google Gemini Chat Model düğümü açılır.
3. Yeni Google Gemini bağlantısı oluşturulur.
4. API anahtarı ilgili alana girilir.
5. Bağlantı test edilir.

API bağlantısı: https://aistudio.google.com/

### 5.2 Tavily API

1. Tavily platformunda hesap oluşturulur.
2. API anahtarı alınır.
3. n8n içerisindeki Tavily Search ve Tavily Extract düğümleri açılır.
4. Tavily kimlik bilgileri oluşturulur.
5. API anahtarı ilgili bağlantıya eklenir.

API bağlantısı: https://tavily.com/

### 5.3 Gmail OAuth2

1. Google Cloud Console üzerinden bir proje oluşturulur.
2. Gmail API etkinleştirilir.
3. OAuth 2.0 kimlik bilgileri yapılandırılır.
4. n8n Gmail bağlantısı oluşturulur.
5. OAuth Client ID ve Client Secret bilgileri girilir.
6. OAuth yönlendirme adresi Google Cloud Console üzerindeki yetkili yönlendirme adreslerine eklenir.
7. Google hesabı üzerinden yetkilendirme tamamlanır.

Google Cloud Console: https://console.cloud.google.com/

**Önemli:** OAuth yönlendirme adresi, n8n Gmail kimlik bilgileri ekranında gösterilen adresle aynı olmalıdır. Yerel kurulumda bu adres genellikle `http://localhost:5678/rest/oauth2-credential/callback` şeklindedir.

## 6. AI Research Agent Kullanımı

AI Research Agent iş akışı açılır.

- Manuel tetikleme ile test çalıştırması yapılabilir.
- Zamanlanmış tetikleme yapılandırılabilir.
- Gemini ve Tavily bağlantılarının aktif olduğu kontrol edilir.
- Gmail bağlantısı üzerinden rapor gönderimi test edilir.

## 7. AI Job Tracker Kullanımı

AI Job Tracker – Antalya İş İlanları iş akışı açılır.

- Araştırma kriterleri ve iş akışı talimatları incelenir.
- Gemini ve Tavily bağlantıları yapılandırılır.
- Gmail rapor alıcısı kullanıcının kendi e-posta adresiyle güncellenir.
- İlk çalıştırma manuel olarak test edilir.
- Sonuçlar kontrol edildikten sonra zamanlanmış çalışma etkinleştirilir.

## 8. Güvenlik ve Önemli Notlar

- API anahtarları herkese açık GitHub deposuna yüklenmemelidir.
- Her kullanıcı kendi API anahtarlarını ve hesap bağlantılarını oluşturmalıdır.
- Gmail bağlantısı kişisel hesap üzerinden yetkilendirilmelidir.
- API servislerinin kullanım limitleri ve ücretlendirme koşulları kontrol edilmelidir.
- İş akışları içe aktarıldıktan sonra eksik kimlik bilgileri yeniden tanımlanmalıdır.
- Docker konteyneri durdurulursa otomasyonlar çalışmaz.

n8n konteynerini durdurmak için:

```powershell
docker stop n8n
```

Tekrar başlatmak için:

```powershell
docker start n8n
```

## 9. Proje Deposu

GitHub: https://github.com/SahinBaskin/AI-Agent-Automation-Project

Bu proje, n8n tabanlı yapay zekâ ajanları ve otomasyon süreçlerinin uygulanmasını göstermek amacıyla geliştirilmiştir.
