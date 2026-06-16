# Staj Günlüğü - 3. Hafta: Operasyonel Hızlanma, Veri Boru Hatları ve RAG Mimarisi Temelleri

Üçüncü haftam; şirket sistemlerine adaptasyon sürecimin tamamlandığı, otonom veri akışlarının hız kazandığı ve gelecekteki akıllı kurumsal asistanlarımız (LLM) için kritik bir altyapı olan **Retrieval-Augmented Generation (RAG)** sisteminin temellerinin atıldığı oldukça üretken bir dönem oldu.

###  Odak Alan 1: Şirket İçi Operasyonel Otomasyonların Ölçeklendirilmesi

Haftanın ilk yarısında, departmanlar arası veri akışını hızlandırmayı ve manuel raporlama süreçlerini otonom hale getirmeyi hedefleyen dört farklı iş akışı (workflow) senaryosuna odaklandım.

* **Otonom Raporlama ve Dağıtım:** Orkestrasyon platformumuz üzerinden, veritabanlarından (Örn: MySQL) anlık verileri çeken, bu verileri yapılandırılmış tablolara (Excel vb.) dönüştüren ve ilgili ekiplere periyodik olarak e-posta yoluyla ulaştıran üç ayrı veri boru hattı kurguladım. Bu süreçlerin ikisi testleri geçerek üretim (production) ortamına alındı.
* **API Mimarilerinde Adaptasyon (REST vs. SOAP):** Kurumsal iletişim ağlarına yönelik bir entegrasyon projesi kapsamında, geleneksel REST API yerine SOAP (Simple Object Access Protocol) mimarisiyle yapılandırılmış servislerle çalıştım. SOAP'un XML tabanlı yapısına ve WSDL (Web Services Description Language) prensiplerine hızla adapte olarak sistemin veri çekme yeteneklerini analiz ettim.
* **Fizibilite ve Zaman Yönetimi Kararları:** İlgili SOAP API entegrasyonu sırasında, sistemin doğası gereği İki Faktörlü Doğrulama (2FA - SMS/E-imza) zorunluluğu olduğunu tespit ettim. Otomasyon süreçlerinde bu tür manuel müdahale gerektiren bariyerlerin, sistemin otonom doğasına aykırı olduğunu ve operasyonel maliyeti artıracağını yöneticilerimle değerlendirerek projeyi şimdilik askıya aldık. Bu durum, mühendislikte "her şeyi otomatize etmek" yerine "neyin otomatize edilmeye değer olduğunu (fizibilite)" belirlemenin önemini pekiştirdi.

###  Odak Alan 2: RAG Sistemi Temelleri ve LLM İçin Sentetik Veri Üretimi

Haftanın en stratejik projesi, şirket içi bilgi birikimini (dokümantasyon, kılavuzlar vb.) kullanarak akıllı asistanlarımızı eğiteceğimiz Soru-Cevap (Q&A) veri setlerinin otonom olarak üretilmesi oldu. Bu benim ilk kurumsal RAG (Retrieval-Augmented Generation) altyapı deneyimimdi.

* **LangChain ve Vektör Veritabanı Mimarisi:** Geleneksel ilişkisel veritabanları yerine, metinlerin bağlamsal anlamlarını (Similarity Search) saklayan Vektör Veritabanı (Vector DB) altyapılarını kurguladım. Şirketin ham dokümanlarını (PDF vb.) doğal dil işleme standartlarına uygun olarak belirli boyutlarda (Chunking) parçalara ayırdım ve vektörize ederek depoladım.
* **Çoklu Ajan (Multi-Agent) Yapısı ile Kalite Kontrolü:** Sentetik veri üretiminde "Halüsinasyon" (Hallucination) riskini minimize etmek için iki farklı yapay zeka ajanı kurguladım:
1. **Üretici Ajan (Generator):** Vektör veritabanından bağlamı çekerek olası Soru-Cevap (Q&A) setlerini üretti.
2. **Değerlendirici Ajan (Evaluator):** Üretilen Q&A setlerinin, kaynağın orijinal anlamına sadık kalıp kalmadığını kontrol eden denetleyici bir rol üstlendi.


* **Maliyet ve Kaynak Optimizasyonu:** AI süreçlerinin bulut tabanlı maliyetlerini kontrol altında tutmak adına, sistemdeki doküman hacmini (chunk sayısı) baz alarak tahmini API maliyetlerini ve üretim süresini hesaplayan algoritmik bir tahminleme fonksiyonu (Cost Estimator) yazdım.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Data Orchestration** | Olay güdümlü platformlar kullanılarak veritabanı sorgularının otomatik raporlara (Excel) dönüşümü ve e-posta dağıtımı süreçleri kurgulandı. |
| **API Integration** | Modern REST API'lerin yanı sıra, kurumsal SOAP API'lerinin XML/WSDL mimarilerine hızlı adaptasyon sağlandı. |
| **RAG & Vector Databases** | Şirket içi dokümanlar parçalara (Chunking) ayrılarak Vektör Veritabanlarına taşındı ve LLM'ler için bağlamsal arama (Similarity Search) altyapısı atıldı. |
| **Multi-Agent Systems** | Sentetik veri (Q&A) üretiminin kalitesini güvence altına almak için Üretici ve Değerlendirici olmak üzere iki farklı AI ajanı çapraz çalıştırıldı. |
| **Engineering Economics** | Yapay zeka projelerinin API maliyetlerini (token bazlı) önceden tahmin eden algoritmik hesaplama araçları geliştirildi. |