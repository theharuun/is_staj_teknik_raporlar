# Staj Günlüğü - 8. Hafta: Otonom İş Akışlarında Dinamik Zamanlama, Kurumsal Risk Yönetimi ve RAG Prototipleme

Sekizinci staj haftam, otonom süreçlerin zamanlanması (scheduling) konusunda bağlama duyarlı algoritmalar geliştirdiğim, kurumsal uyumluluk (compliance) çerçevesinde stratejik proje kararları aldığım ve büyük yapay zeka (LLM) projelerimiz için ilk Kavram Kanıtlama (Proof of Concept - PoC) çalışmalarını sunduğum bir dönem oldu.

###  Odak Alan 1: Bağlama Duyarlı (Context-Aware) ve Dinamik Zamanlama Mimarisi

İş birimlerinden gelen raporlama otomasyonu taleplerinin salt periyodik (aylık, üç aylık) olmaktan çıkıp, iş günlerine duyarlı hale gelmesi üzerine zamanlama mimarisinde köklü bir değişikliğe gittim.

* **Statik Zamanlayıcılardan Dinamik Algoritmalara Geçiş:** Standart kronolojik tetikleyicilerin (CRON jobs) resmi tatillerde veya hafta sonlarında gereksiz/hatalı çalışmasını önlemek için akıllı bir hesaplama algoritması geliştirdim.
* **Harici Takvim API Entegrasyonu:** Algoritmayı, ulusal tatil günlerini ve mesai takvimlerini dinamik olarak çeken harici takvim API'leri ile entegre ettim. Sistem, belirlenen raporlama periyodunun resmi tatile denk gelip gelmediğini kontrol ederek, otomasyonu "takip eden ilk iş gününde" çalışacak şekilde otonom olarak yeniden planlıyor.
* Bu geliştirme, otomasyonların güvenilirliğini artırırken iş birimlerine gönderilen raporların zamanlamasını tam kurumsal standartlara oturttu.

###  Odak Alan 2: Kurumsal Uyum (Compliance) ve Stratejik Kaynak Yönetimi

Önceki haftalarda dış platformlara otonom erişim sağlamak amacıyla üzerinde çalıştığım ve teknik engellerini başarıyla aştığım modül üzerine yöneticilerimle stratejik bir değerlendirme yaptık.

* **Risk Analizi ve Proje Yaşam Döngüsü:** Sistemin teknik olarak çalışabilir (feasible) olması başarılmış olsa da, dış sistemlere robotik erişim süreçlerinin şirketin uzun vadeli bilgi güvenliği ve uyumluluk (compliance) prosedürleri çerçevesinde risk yaratabileceği değerlendirildi.
* **Stratejik Pivot:** Bir mühendis olarak, teknik bir problemi çözmenin ötesinde, kurumsal kaynakların ve risklerin doğru yönetilmesinin esas olduğunu deneyimledim. Bu doğrultuda proje kontrollü bir şekilde durduruldu (deprecated) ve mevcut efor/kaynaklar, iş birimlerine doğrudan katma değer sağlayacak diğer öncelikli otomasyon projelerine yönlendirildi.

###  Odak Alan 3: RAG Mimarisi İçin Kavram Kanıtlama (PoC) ve Prototipleme

Gelecekteki kapsamlı Büyük Dil Modeli (LLM) entegrasyonlarımızın ilk adımı olarak, yöneticilerime sunulmak üzere RAG (Retrieval-Augmented Generation) tabanlı bir asistan prototipi geliştirdim.

* **Prototip (PoC) Geliştirme:** Sistem mimarisinin potansiyelini görselleştirmek amacıyla, sınırlı ve izole bir veri seti (benchmark verileri) kullanılarak hafif bir RAG altyapısı kurgulandı.
* **Asenkron İletişim (Webhook) Entegrasyonu:** Kullanıcıların etkileşime girebileceği bir sohbet arayüzü (Chat UI) ile arka plandaki veri işleme orkestratörü arasındaki iletişim, asenkron Webhook mimarisiyle sağlandı. Kullanıcıdan alınan metinler (prompt) işlenerek anında bağlamsal yanıtlara dönüştürüldü.
* Bu demo, projenin kurumsal ölçekte tüm ürün ve dökümanları kapsayacak şekilde genişletilmesi için gerekli olan mimari onayın (buy-in) alınmasında kritik bir rol oynadı.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Dinamik Zamanlama (Smart Scheduling)** | İş günleri ve ulusal tatilleri hesaplayan API entegrasyonlarıyla, **bağlama duyarlı (context-aware)** otonom başlatma algoritmaları kurgulandı. |
| **Kurumsal Risk ve Kaynak Yönetimi** | Projelerin teknik başarısının yanı sıra bilgi güvenliği ve uyumluluk (compliance) metriklerine göre değerlendirilerek eforun stratejik yönlendirilmesi deneyimlendi. |
| **Rapid Prototyping (Hızlı Prototipleme)** | Büyük ölçekli yapay zeka projeleri öncesinde, yönetime sunulmak üzere Webhook tabanlı, hafif ve izole bir **Kavram Kanıtlama (PoC)** demosu hazırlandı. |
| **API ve Arayüz Entegrasyonu** | Kullanıcı arayüzleri ile arka plan orkestrasyon araçları arasındaki veri iletişimini sağlamak için asenkron **Webhook** mimarileri kullanıldı. |