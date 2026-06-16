# Staj Günlüğü - 2. Hafta: Kurumsal Süreç Otomasyonları, Veri Mühendisliği ve NLP Altyapısı

İkinci haftam, otomasyon yeteneklerini şirketin operasyonel işleyişine entegre etme ve makine öğrenmesi (ML) tabanlı veri analiz süreçleri için sağlam bir altyapı kurma hedefleriyle şekillendi. Bu süreçte, veri ardışık düzenlerini (data pipelines) genişleterek operasyonel verimliliği artıran kurumsal çözümler geliştirdim.

###  Odak Alan 1: Operasyonel Süreç Otomasyonları ve Durum Yönetimi

Haftanın başlangıcında, departmanlar arası bilgi akışını hızlandırmak ve manuel takip yükünü azaltmak amacıyla olay güdümlü (event-driven) otomasyon senaryoları üzerine çalıştım.

* **Durum İzleme ve Bildirim Sistemleri:** Ürün veya operasyonel süreçlerdeki durum değişikliklerini anlık olarak algılayan ve ilgili ekiplere otomatik bildirimler ileten entegrasyonlar tasarladım. Bu sayede süreçlerdeki hata payı minimize edilerek çevik bir iletişim ağı sağlandı.
* **Veri Tekilleştirme (State Management):** Geliştirilen otomasyonların aynı bildirimleri veya verileri tekrar tekrar işlemesini (mükerrer kayıt) önlemek adına, veritabanı seviyesinde durum yönetimi ve hafıza (memory) mekanizmaları kurguladım.

###  Odak Alan 2: Doküman Analizi ve Yapay Zeka Entegrasyonu

Şirket için stratejik öneme sahip duyuru ve araştırma metinlerinin otonom bir şekilde takip edilmesi ve analiz edilmesi amacıyla çok katmanlı bir veri işleme mimarisi geliştirdim.

* **Metin Çıkarma (OCR) ve İşleme:** Kaynak belgelerdeki verilerin standart salt metin formatında olmadığı (görsel tabanlı PDF vb.) durumlarda, sürece Optik Karakter Tanıma (OCR) teknolojilerini entegre ettim. Böylece karmaşık dokümanlardan yüksek doğrulukla veri elde edilebilir hale gelindi.
* **Doğal Dil İşleme (NLP) ile Özetleme:** Çıkarılan ham metinleri Büyük Dil Modelleri (LLM) ile entegre ederek, içeriğin bağlamını anlayan ve ilgili ekiplere otomatik özet raporlar sunan bir analiz boru hattı (pipeline) kurdum.

###  Odak Alan 3: Veri Mühendisliği ve Mikroservis Mimarisi

Dış kaynaklardan sürekli, ölçeklenebilir ve kararlı bir şekilde veri toplayabilmek için sistem mimarisini standart otomasyon araçlarının ötesine taşıdım.

* **Özel API Geliştirme (Python & FastAPI):** Veri çekme süreçlerindeki esnekliği ve kararlılığı artırmak amacıyla, standart entegrasyon araçları yerine Python ve FastAPI kullanarak kuruma özel bir veri işleme mikroservisi geliştirdim.
* **Güvenli Ağ İletişimi:** Geliştirilen bu bağımsız mikroservisin, merkezi orkestrasyon platformumuz ile güvenli ve kesintisiz bir şekilde haberleşebilmesi için gerekli ağ tünelleme ve iletişim protokollerini yapılandırdım.

###  Odak Alan 4: Yerel NLP Modeli İçin Veri Hazırlığı

Uzun vadeli yapay zeka stratejimiz doğrultusunda, harici modellere olan bağımlılığı azaltmak için kendi iç yapımızda çalışacak Doğal Dil İşleme (NLP) modellerinin altyapı çalışmalarına başladım.

* **Etiketli Veri Üretimi:** Şirkete özgü duygu analizi (Sentiment Analysis) veya varlık ismi tanıma (NER) gibi modellerin eğitilebilmesi için, toplanan verilerin yapılandırılması ve etiketlenmesi süreçlerini yürüttüm.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Durum Koruma (State Management)** | Otomasyonlarda mükerrer işlemleri önlemek için veritabanı mimarileri üzerinde veri tekilleştirme ve hafıza algoritmaları kurgulandı. |
| **Doküman İşleme (OCR & NLP)** | Görsel tabanlı belgelerden OCR teknolojisi ile metin elde etme ve bu metinleri AI modelleriyle analiz ederek otomatik raporlama süreçleri entegre edildi. |
| **Mikroservis Geliştirme** | Operasyonel esnekliği artırmak adına Python ve FastAPI kullanılarak izole, ölçeklenebilir ve özel veri işleme API'leri geliştirildi. |
| **Model Eğitimi Altyapısı** | Kuruma özel NLP modellerinin eğitilebilmesi için gerekli olan yapılandırılmış ve etiketlenmiş veri setlerinin üretim süreçlerine başlandı. |