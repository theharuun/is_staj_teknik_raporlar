# Staj Günlüğü - 9. Hafta: Endüstriyel ETL Boru Hatları, Çoklu İş Parçacıklı Veri Mühendisliği ve RAG Analizi

Dokuzuncu haftam, şirketin gelecekteki en vizyoner projelerinden biri olan **AI Destekli Bilgi ve Satış Asistanı** sisteminin omurgasını oluşturan veri mimarilerini derinlemesine analiz ettiğim ve endüstriyel ölçekte veri mühendisliği pratikleri (Data Engineering) kazandığım bir dönem oldu.

###  Odak Alan 1: Operasyonel Çeviklik ve Kurumsal Raporlama

Haftanın başında, iş birimlerinden gelen acil raporlama taleplerini karşılayarak operasyonel sürekliliği sağladım.

* **Dinamik Bütçe Raporlama Akışı:** İlgili departmanların bütçe izleme süreçlerini otonom hale getirmek için veritabanı ile e-posta dağıtım sistemleri arasında bir entegrasyon kurguladım. Karmaşık veri setlerini, kurumsal iletişim standartlarına uygun HTML tablolarına dönüştürerek periyodik olarak raporlayan bu otomasyon, veri görselleştirme ve yapılandırma konusundaki pratiklerimi pekiştirdi.

###  Odak Alan 2: Kurumsal Bilgi Asistanı (AI Copilot) İçin ETL Mimarisi ve Veri Boru Hattı Analizi

Haftanın ana odak noktası, şirketin ürün ekosistemini yapay zeka asistanlarına bağlayacak olan uçtan uca ETL (Extract, Transform, Load) boru hattının mimari analizi ve optimizasyonu oldu.

**1. Çoklu İş Parçacıklı (Multi-Thread) Veri İşleme:**
Sistemin orkestrasyon katmanını analiz ederek, büyük veri kümelerinin işlenmesinde Çoklu İş Parçacığı (Multi-Threading) kullanımının çıkarım hızını (throughput) nasıl maksimize ettiğini pratik ettim. Hata yönetimi (Try-Except blokları), işlem loglama (Logging) ve iş parçacıkları arası veri senkronizasyonu gibi üretim (production) ortamı standartlarını doğrudan deneyimledim.

**2. Veri Zenginleştirme (Data Enrichment) ve Ön İşleme (Preprocessing):**
Veriyi işleyen Worker servislerinin görevlerini derinlemesine inceledim:

* *Birleştirme (Join):* İlişkisel veritabanından gelen temel ticari verilerin (fiyat, stok), dış kaynaklardan toplanan teknik verilerle (özellikler, modeller) algoritmik olarak nasıl birleştirilip zenginleştirildiğini analiz ettim.
* *Temizleme ve Parçalama (Chunking):* Metin içeriklerindeki anlamsız veri gürültülerinin temizlenmesi (Data Sanitization) ve temizlenen metinlerin RAG (Retrieval-Augmented Generation) sisteminin bağlam penceresine (Context Window) en uygun boyutta parçalara (Chunk) ayrılması süreçlerini optimize ettim.

**3. Gelişmiş Veri Toplama Katmanı (Advanced Data Acquisition):**
Dış veri kaynaklarından beslenen sistemlerin kararlılığını sağlamak amacıyla gelişmiş stratejiler analiz edildi:

* *Profil İzolasyonu:* Çoklu iş parçacığı mimarisinde, her bir işlemin bağımsız tarayıcı profilleriyle yürütülerek oturum çakışmalarının (session/cookie interference) nasıl engellendiğini gözlemledim.
* *Dirençli Sistemler (Resilient Systems):* Veri toplama süreçlerinin, dış platformlardaki güvenlik protokollerine takıldığında durmak yerine, başarısız denemelerden kendini otonom olarak kurtaran (Self-Healing) hata işleme stratejilerini kurguladım.

**4. Vektör Veritabanı ve Şema Tasarımı:**
RAG sisteminin kalbi olan veritabanı şemasını analiz ettim. Geleneksel tabloların ötesinde, vektör (Embedding) karşılıklarının ve metadata (veri kaynağı, içerik tipi) bilgilerinin sisteme nasıl entegre edildiğini öğrendim. Bu yapı, yapay zekanın sadece metinleri eşleştirmesini değil, "kullanıcı yorumu" ile "teknik özellik" arasındaki bağlamsal farkı (Meta-Search / Filtering) anlayabilmesini sağlamaktadır.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Endüstriyel ETL Mimarisi** | Büyük veri setlerini işlemek için Çoklu İş Parçacığı (Multi-Threading) destekli, hata tolere edebilen (fault-tolerant) veri boru hatlarının analizi ve yönetimi. |
| **Veri Zenginleştirme (Data Enrichment)** | Farklı kaynaklardan (İlişkisel DB ve Dış Kaynaklar) gelen parçalı verilerin, yapay zeka modellerinin anlayabileceği formatta temizlenip (Sanitization) birleştirilmesi. |
| **İleri Düzey Sistem Direnci** | Otonom veri toplama modüllerinin, dış engellere karşı kendini iyileştiren (Self-Healing) ve izole profillerle çalışan dayanıklı yapılarının kurgulanması. |
| **RAG İçin Vektör Şema Tasarımı** | Metin gömmelerinin (Embeddings) ve anlamsal etiketlemelerin (Metadata), sorgu kalitesini ve hızını artıracak şekilde yapılandırılması. |

###  Gelecek Hafta Hedefleri

* **Çok Boyutlu Veri Entegrasyonu (Faz 3):** AI asistanının bilgi dağarcığını genişletmek için; ürün incelemeleri, kullanıcı yorumları ve rehber içeriklerin sisteme çekilerek RAG tabanına uygun şekilde etiketlenmesi (Metadata Tagging).
* **AI API Uç Noktası Tasarımı (Faz 4):** Kullanıcı sorgularını karşılayıp vektör veritabanıyla haberleşecek ve sonucu dinamik olarak üretecek Backend (FastAPI tabanlı) yönlendirme uç noktalarının (Endpoints) mimari tasarımına başlanması.