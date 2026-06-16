# Staj Günlüğü - 11. Hafta: Hibrit RAG Mimarisi Kod Entegrasyonu ve Dinamik Kurumsal Raporlama

On birinci haftam, geçtiğimiz hafta mimarisini tasarladığım "Niyet Odaklı Hibrit RAG" sisteminin kod düzeyinde çekirdek entegrasyonlarını tamamladığım ve çapraz iş birimleri için yüksek karmaşıklığa sahip kişiselleştirilmiş raporlama otomasyonlarını test ortamına aldığım bir süreç oldu.

###  Odak Alan 1: Rol Bazlı (Role-Based) Dinamik Kurumsal Raporlama

Şirket içi bilgi akışını optimize etmek amacıyla, farklı iştiraklerin ve iş birimlerinin karmaşık raporlama ihtiyaçlarını tek bir otonom boru hattında (pipeline) birleştirdim.

* **Dinamik İçerik ve Şablonlama:** Geliştirilen otomasyon, alıcıların kurumsal rollerine (yönetici, operasyon uzmanı vb.) göre rapor içeriklerini ve veri yoğunluğunu dinamik olarak değiştiriyor. Veriler, alıcının ihtiyacına göre özet tablolar veya detaylı veri setleri halinde HTML/Excel formatlarında kişiselleştirilerek e-posta yoluyla dağıtılıyor.
* **Güvenilirlik ve Kabul Testleri (UAT):** İnsan müdahalesi olmadan çalışacak bu kritik sistemin kararlılığını kanıtlamak adına, sistemi 30 günlük detaylı bir gölge test (shadow testing) sürecine dahil ettim. Testlerin başarıyla tamamlanmasının ardından sistemin tam otonom olarak (manuel onaysız) canlıya alınması planlandı.

###  Odak Alan 2: Hibrit RAG Sisteminin Kodsal Entegrasyonu ve Geliştirilmesi

Teorik mimarisi tamamlanan yapay zeka asistanının, deterministik (kural tabanlı) ve semantik (anlamsal) arama katmanlarını kod düzeyinde birleştirdim.

**1. Doğal Dilden Yapılandırılmış Sorguya (NL2SQL) Geçiş:**

* Kullanıcıların serbest metin formatındaki girdilerinden (prompt), Büyük Dil Modelleri (LLM) kullanılarak marka, fiyat aralığı veya teknik limitler gibi kesin kriterlerin otonom olarak çıkarılmasını sağladım.
* Bu niyet çıkarımı (Intent Extraction), arka planda dinamik olarak yapılandırılmış sorgulara (SQL/Filtre) dönüştürülerek, milyonlarca olasılık içeren ürün havuzunun saniyeler içinde hedef odaklı ve kesin bir şekilde daraltılmasını (Hard Filtering) sağladı.

**2. Semantik Eşleştirme ve Çıktı Zenginleştirme:**

* Kural tabanlı daraltılmış havuz içerisinde, kullanıcının soyut niyetini karşılayan en uygun sonuçları bulmak için Vektör Araması (Soft Search) katmanını entegre ettim. Sistem çıktılarının yalnızca metin odaklı olmaktan çıkarılıp, kurumsal arayüz entegrasyonlarına uygun şekilde görsel ve yönlendirme bağlantılarıyla (UI hazırlığı) zenginleştirilmesi sağlandı.

**3. Müşteri Deneyimi (Tier 5) Entegrasyonu:**

* Sistem yanıtlarının güvenilirliğini ve derinliğini artırmak için, teknik spesifikasyonların ötesine geçerek "Kullanıcı Deneyimi" verilerinin (kullanıcı yorumları ve değerlendirmeler) sisteme entegre edilmesi kararlaştırıldı. Bu sayede yapay zeka, donanımların sadece kağıt üzerindeki verilerini değil, gerçek dünya kullanım senaryolarını da analiz edebilecek bir vizyona kavuştu.

**4. Yatay Ölçeklendirme (Horizontal Scaling) Planlaması:**

* Başlangıç kategorisinde (dikey) rüştünü ispatlayan sistemin, veri karmaşıklığının çok daha yüksek olduğu Merkezi İşlem Birimi (CPU) ve Grafik İşlem Birimi (GPU) gibi teknik kategorilere yatay olarak ölçeklendirilmesi için gerekli veri boru hatlarının (Data Pipelines) stratejik planlaması ve kaynak analizi tamamlandı.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **NL2SQL ve Dinamik Filtreleme** | Doğal dil girdilerinden LLM aracılığıyla yapılandırılmış sorgular (SQL) üreterek, devasa veri havuzlarını deterministik kurallarla daraltma becerisi. |
| **Hibrit Arama Entegrasyonu** | Kural tabanlı filtreleme ile semantik vektör aramasını (Soft Search) aynı kod akışında birleştirerek arama optimizasyonu sağlama. |
| **Rol Bazlı Otonom Raporlama** | Çapraz iş birimlerinden alınan verileri, alıcının kurumsal rolüne ve yetkisine göre kişiselleştirerek (Role-based Reporting) otonom dağıtma. |
| **Sistem Ölçeklendirme Stratejisi** | Kanıtlanmış mimarileri (PoC), farklı ve daha karmaşık veri setlerine (CPU/GPU kategorileri) yatay (horizontal) olarak genişletme planlaması. |