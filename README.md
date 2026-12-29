# AI Agent Automation Project

**n8n, Google Gemini ve Tavily kullanılarak geliştirilen yapay zekâ destekli araştırma ve iş ilanı takip otomasyonları.**

## 1. Proje Hakkında

Bu projenin amacı, yapay zekâ ajanları ve otomasyon teknolojilerinden yararlanarak araştırma, bilgi toplama, analiz ve raporlama süreçlerini otomatikleştirmektir.

Proje kapsamında iki farklı AI Agent geliştirilmiştir:

- **AI Research Agent:** Yapay zekâ, teknoloji ve iş dünyasındaki gelişmeleri araştırır ve raporlar.
- **AI Job Tracker:** Antalya'daki iş ilanlarını takip eder, ilanları analiz eder ve sonuçları e-posta ile raporlar.

## 2. Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| n8n | İş akışlarının oluşturulması ve otomasyonu |
| Docker | n8n çalışma ortamının kurulması |
| Google Gemini | Yapay zekâ destekli analiz ve içerik üretimi |
| Tavily Search | İnternette bilgi ve ilan araştırması |
| Tavily Extract | Web sayfalarından içerik çıkarılması |
| Gmail | Otomatik rapor gönderimi |

## 3. Geliştirilen Ajanlar

### 3.1 AI Research Agent – Araştırma Asistanı

**Amaç:** Belirlenen araştırma konularında güncel bilgileri toplamak, değerlendirmek ve rapor hâline getirmek.

**Temel özellikler:**
- Yapay zekâ ve teknoloji gelişmelerini araştırma.
- İş dünyası ve gelecek trendlerini takip etme.
- Tavily Search ile internet araştırması yapma.
- Tavily Extract ile web sayfalarından içerik alma.
- Google Gemini ile bilgileri analiz etme ve rapor oluşturma.
- Gmail üzerinden rapor gönderme.
- Manuel ve zamanlanmış tetikleme seçenekleri.

### 3.2 AI Job Tracker – Antalya İş İlanları

**Amaç:** Antalya ve çevresindeki belirlenen pozisyonlara yönelik iş ilanlarını takip etmek ve sonuçları raporlamak.

**Temel özellikler:**
- İş ilanlarını otomatik araştırma.
- Belirlenen pozisyon ve konum kriterlerini değerlendirme.
- Tavily Search ile ilan araştırma.
- Tavily Extract ile ilan içeriklerini inceleme.
- Google Gemini ile sonuçları analiz etme.
- Yeni ve aktif ilanları belirlenen takip kriterlerine göre sınıflandırma.
- Gmail üzerinden sonuç raporu gönderme.

## 4. Sistem Mimarisi ve Çalışma Mantığı

Ajanların genel çalışma süreci aşağıdaki adımlardan oluşur:

1. **Tetikleme:** Manuel veya zamanlanmış tetikleyici iş akışını başlatır.
2. **Araştırma:** Tavily üzerinden internet kaynakları araştırılır.
3. **İçerik çıkarma:** İlgili web sayfalarından bilgiler alınır.
4. **Analiz:** Google Gemini elde edilen bilgileri değerlendirir.
5. **Raporlama:** Sonuçlar düzenlenerek rapor hâline getirilir.
6. **Bildirim:** Gmail aracılığıyla rapor gönderilir.

## 5. Kurulum ve Kullanım

Projeyi kendi bilgisayarında çalıştırmak isteyen kullanıcıların aşağıdaki bileşenlere ihtiyacı vardır:

- Docker Desktop
- n8n
- Google Gemini API erişimi
- Tavily API erişimi
- Gmail bağlantısı

### Genel kurulum adımları

1. Docker Desktop kurulur ve çalıştırılır.
2. n8n çalışma ortamı Docker üzerinden başlatılır.
3. GitHub deposundan ilgili JSON iş akışı dosyası indirilir.
4. n8n arayüzünde iş akışı JSON dosyası içe aktarılır.
5. Google Gemini, Tavily ve Gmail bağlantıları kullanıcının kendi hesaplarıyla yapılandırılır.
6. İş akışı test edilir ve otomatik çalışması isteniyorsa etkinleştirilir.

**Not:** JSON dosyaları iş akışlarının yapısını içerir. API anahtarları ve hesap bağlantıları güvenlik nedeniyle paylaşılmaz. Her kullanıcı kendi kimlik bilgilerini oluşturmalıdır.

## 6. Güvenlik

- API anahtarları ve erişim bilgileri GitHub üzerinde paylaşılmamalıdır.
- Gmail ve diğer servis bağlantıları kişisel hesaplar üzerinden yapılandırılmalıdır.
- Paylaşılan iş akışları içe aktarıldıktan sonra kimlik bilgileri yeniden tanımlanmalıdır.
- Kullanılan API servislerinin erişim ve kullanım limitleri dikkate alınmalıdır.

## 7. Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| `AI_Research_Agent.json` | AI Research Agent iş akışı |
| `AI_Job_Tracker.json` | AI Job Tracker iş akışı |
| `README.md` | Proje tanıtımı ve genel açıklamalar |
| `INSTALLATION.md` | Kurulum rehberi |
| `CONFIGURATION.md` | API ve bağlantı yapılandırma rehberi |

## 8. Projenin Geliştirilme Amacı

Bu çalışma, yapay zekâ ajanlarının gerçek hayattaki araştırma ve bilgi takip süreçlerinde nasıl kullanılabileceğini göstermek amacıyla geliştirilmiştir.

Proje ile manuel araştırma süreçlerinin azaltılması, bilgiye erişimin kolaylaştırılması ve raporlama işlemlerinin otomatikleştirilmesi hedeflenmektedir.

---

**Project:** AI Agent Automation Project  
**Platform:** n8n  
**AI Model:** Google Gemini  
**Research Tool:** Tavily  
**Notification:** Gmail


## 9. Workflow Ekran Görüntüleri

### AI Research Agent – Araştırma Asistanı

![AI Research Agent Workflow](AI_Research_Agent_Workflow.png)

### AI Job Tracker – Antalya İş İlanları

![AI Job Tracker Workflow](AI_Job_Tracker_Workflow.png)
