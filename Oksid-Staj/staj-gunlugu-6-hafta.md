# Staj Günlüğü - 6. Hafta: Mikroservis Mimarisi ile Tam Otonom Doküman Yönetim Sistemi

Altıncı haftam, dış kurumlarla olan iletişim süreçlerini dijitalleştiren, çok katmanlı ve tam otonom bir "Kurumsal Doküman Bildirim Sistemi"nin mimari tasarımını ve canlıya alınma sürecini tamamladığım oldukça kritik bir dönem oldu. Bu süreç, farklı mikroservisleri veri bütünlüğünden taviz vermeden tek bir amaca hizmet edecek şekilde orkestre etme konusunda üst düzey pratik sağladı.

###  Odak Alan 1: Kritik Kurumsal Doküman Bildirim Sistemi (Uçtan Uca Mimari)

Dış portallardan gelen hassas kurumsal bildirimlerin insan müdahalesi olmadan indirilmesi, yapay zeka ile analiz edilerek sınıflandırılması ve ilgili departmanlara güvenli bir şekilde iletilmesi için uçtan uca otonom bir veri boru hattı (data pipeline) inşa ettim.

**Sistem Mimarisi ve Entegrasyon Zinciri:**
Sistem, dört ana bileşenin asenkron olarak haberleştiği bir mikroservis mimarisi üzerine kuruldu:

1. **Otonom Worker Servisleri:** Dış kaynaklardan veri toplama ve dosya indirme süreçlerini yöneten arka plan görevlileri.
2. **API Geçidi (Gateway):** Worker servisleri ile orkestrasyon katmanı arasındaki iletişimi sağlayan, görev tetikleme ve durum yönetimi uç noktalarını (endpoints) barındıran ara katman.
3. **İş Akışı Orkestratörü:** Veri akış mantığını, koşullu yönlendirmeleri ve departmanlar arası dağıtımı yöneten merkezi kontrol ünitesi.
4. **Yapay Zeka (AI) Katmanı:** İndirilen kompleks dokümanların içeriğini ve görsel yapısını analiz ederek anlamsal sınıflandırma yapan model katmanı.

**Güvenli Erişim ve Otonom Akış:**

* Dış platform entegrasyonlarında karşılaşılan erişim ve doğrulama protokolleri, yapay zeka destekli servislerle otonom hale getirilerek sistem sürekliliği sağlandı.
* Merkezi orkestratörün tetiklemesiyle çalışan worker servisleri, yeni dokümanları ve ilişkili ek dosyaları indirerek geçici bir veri havuzuna (staging area) alır.
* Yapay zeka katmanı, ana dokümanı analiz ederek içeriğin hangi departmanı (Finans, Hukuk vb.) ilgilendirdiğini tespit eder.
* **Veri Bütünlüğü (Data Integrity):** Sınıflandırılan ana dokümana, sistemdeki benzersiz ID'ler kullanılarak ilişkili tüm ek dosyalar otonom olarak geri bağlanır ve ilgili departmana eksiksiz bir paket olarak iletilir.

###  Odak Alan 2: Eşzamanlılık (Concurrency) ve "Race Condition" Yönetimi

Sistemin üretim (production) ortamındaki yük testleri sırasında, asenkron çalışan servislerin veri manipülasyonunda çakışmalar (Race Condition) yaşayabileceğini tespit ettim.

* **Problem:** Dağıtım katmanı (orkestratör) e-postaları gönderirken, arka planda çalışan dosya yönetim servislerinin aynı dosyaları taşımaya veya silmeye çalışması veri kayıplarına yol açma riski taşıyordu.
* **Mühendislik Çözümü:** Bu eşzamanlılık problemini çözmek için durum yönetimi (State Management) prensiplerini devreye soktum. API geçidine, işlemin başarıyla bittiğini doğrulayan yeni bir "durum bildirim" uç noktası ekledim. Orkestratör, dağıtım işlemini başarıyla tamamladığında bu uç noktaya bir onay sinyali gönderiyor; worker servisleri dosyaları ancak bu onayı aldıktan sonra arşiv dizinine taşıyor. Bu sayede yarış durumu (Race Condition) tamamen ortadan kaldırılarak sistem güvenilirliği garanti altına alındı.

###  Odak Alan 3: Veri Gruplama ve Otonom Raporlama

Büyük mimari projenin yanı sıra, şirket içi veri akışlarını hızlandırmak için yeni bir raporlama otomasyonunu daha canlıya aldım. Veritabanından çekilen karmaşık veri setlerinin, algoritmik filtrelerle belirli kriterlere göre gruplandırılması ve oluşan farklı veri kümelerinin ilgili operasyon ekiplerine izole bir şekilde e-postalanması süreci otonom hale getirildi.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Mikroservis Orkestrasyonu** | Veri toplama, API, AI ve iş akışı katmanlarının (Worker, Gateway, Orchestrator) birbirleriyle asenkron ve hatasız haberleştiği mimariler kurma becerisi kazanıldı. |
| **Eşzamanlılık (Concurrency) Yönetimi** | "Race Condition" risklerini tespit edip, durum bildirim (State Management) API'leri ile bu çakışmaları önleyerek veri bütünlüğünü sağlama vizyonu gelişti. |
| **AI Tabanlı Sınıflandırma** | Doküman içeriklerinin yapay zeka ile analiz edilerek (Document AI) kurumsal departman rotalarının dinamik olarak belirlenmesi süreçleri entegre edildi. |
| **Veri Bütünlüğü (Data Integrity)** | İlişkisel verilerin (ana doküman ve ekleri) ID bazlı haritalama yöntemleriyle sistemin başından sonuna kadar eksiksiz korunması sağlandı. |

###  Gelecek Hafta Hedefleri

* **İç Sistemler İçin Web Arayüzü Geliştirilmesi:** Takım arkadaşlarımla birlikte, arka planda çalışan otonom veri toplama ve sınıflandırma (AI) altyapılarının, kullanıcıların etkileşime girebileceği bir web arayüzüne (PHP tabanlı) entegre edilmesi süreçlerine başlanması. Benim rolüm, bu altyapının arka plan mantığını ve veri boru hatlarını sağlamak olacaktır.