# Staj Günlüğü - 5. Hafta: Makine Öğrenmesi Mimari Optimizasyonları ve Operasyonel Çeviklik

Stajımın beşinci haftası, hem farklı departmanların operasyonel yükünü hafifletecek çevik raporlama çözümleri geliştirdiğim hem de uzun süredir planlanan karmaşık bir "Görsel Doğrulama ve Otomatik Giriş" mimarisinde kritik mühendislik kararları aldığım bir hafta oldu.

###  Odak Alan 1: Şirket İçi Operasyonlarda Çeviklik ve Planlama

Hafta boyunca, İş Geliştirme ve Finans departmanlarının periyodik raporlama ihtiyaçlarına yönelik hızlı ve entegre çözümler kurguladım.

* **Dinamik Raporlama Boru Hatları:** İş birimlerinin kullandığı veri analitiği araçlarından düzenli olarak veri çeken, bu verileri yapılandırılmış tablolara dönüştüren ve ilgili ekiplere otomatik olarak yönlendiren iş akışlarını hayata geçirdim.
* **Finansal Otomasyon Planlaması:** Finans departmanının manuel yükünü azaltmak amacıyla gerçekleştirilen toplantılar sonucunda, belirli finansal metriklere göre listeler oluşturan üç farklı otomasyon mimarisi tasarlandı ve ilk fazı hemen aktif edilerek kullanıma sunuldu. Bu süreç, kurumsal ihtiyaçları proaktif bir şekilde analiz edip teknik çözüme kavuşturma yetkinliğimi pekiştirdi.

###  Odak Alan 2: Görüntü İşleme Süreçleri ve Maliyet/Verimlilik Odaklı Mimari Kararlar

Haftanın en zorlu mühendislik problemi, dış kaynaklı bir platforma güvenli bir şekilde otonom erişim sağlamak için geliştirilen görüntü işleme (Computer Vision) modelinde yaşandı.

* **Derin Öğrenme Mimarilerinde Katman Optimizasyonu:** Platform girişlerindeki görsel doğrulama adımlarını otonom hale getirmek için yerel bir makine öğrenmesi modeli üzerine çalıştım. Ancak mevcut model mimarisindeki bazı sinir ağı katmanlarının (neural network layers) modern frameworklerde kullanım dışı (deprecated) olduğunu tespit ettim. Literatür araştırmalarım sonucunda, model mimarisini güncel ve desteklenen katman yapılarıyla yeniden tasarlayarak (Refactoring), modelin modern standartlarda sorunsuz bir şekilde derlenmesini (compilation) ve kaydedilmesini sağladım.
* **Fizibilite ve Hibrit AI Yaklaşımı:** Model mimarisi düzeltilmiş olsa da, hedef platformun görsel gürültü yapısı ile eldeki veri setinin tam uyuşmadığını fark ettim. Modeli sıfırdan eğitmenin getireceği zaman ve kaynak maliyetini yöneticimle değerlendirdik. İşlemin günlük frekansının düşük olması sebebiyle, yerel modeli eğitmek yerine Görsel Dil Modelleri (Vision-Language Models / VLM) tabanlı hibrit bir çözüme geçiş yapma kararı aldık. Bu durum, "her sorunu kodla çözmek" yerine "en optimum ve maliyet-etkin çözümü seçme" vizyonumu geliştirdi.
* **Gelecek İçin Veri Stratejisi (Data Pipeline):** Mevcut sorunu VLM entegrasyonu ile hızlıca çözerken, sistemin arka planına otonom bir veri toplama modülü ekledim. Bu modül, sistemin karşılaştığı görsel örnekleri anonimleştirerek yerel bir havuzda biriktiriyor. Böylece gelecekte, dış servislere bağımlı kalmadan kendi yerel modelimizi eğitmek (Finetuning) için gerekli olan yüksek kaliteli ve etiketli veri setinin temellerini atmış oldum.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Mimari Refactoring** | Eski veya kullanım dışı (deprecated) kalmış makine öğrenmesi katmanlarını tespit edip, modern kütüphanelere uygun şekilde yeniden yapılandırma (Refactoring) becerisi kazanıldı. |
| **Engineering Economics (Fizibilite)** | Operasyonel frekanslara ve kaynak maliyetlerine (ROI) bakarak, yerel model eğitimi ile bulut tabanlı AI çözümleri arasında rasyonel mimari geçişler yapabilme vizyonu gelişti. |
| **Geleceğe Yönelik Veri Stratejisi** | Anlık sorunlar çözülürken bile, ileride kullanılacak yapay zeka modelleri için arka planda otonom veri toplama (Data Collection) hatları kurma pratiği edinildi. |
| **Çevik (Agile) İş Teslimatı** | Farklı departmanlardan gelen anlık veri analitiği ve raporlama taleplerini, iş akışı araçları üzerinden hızla üretim (production) ortamına alma refleksleri güçlendi. |

###  Gelecek Hafta Hedefleri

* **Otonom Doküman İşleme Hattının Tamamlanması:** Güvenli giriş aşaması tamamlanan sistemde; içerideki dokümanların (PDF vb.) otomatik indirilmesi, analiz edilmesi ve ilgili departmanlara sınıflandırılarak dağıtılması sürecini uçtan uca devreye almak.
* **LLM İnce Ayar (Finetuning) Hazırlıkları:** Mevcut soru-cevap (Q&A) veri setlerinin kalitesini artırmak ve modellerin kurumsal bağlama daha iyi adapte olabilmesi için eğitim (Finetuning) altyapısını hazırlamak.
* **Model Performans (Benchmark) Analizleri:** Kurumsal donanım kısıtları çerçevesinde çalışabilecek farklı yapay zeka modellerinin çıkarım (inference) ve verimlilik metriklerini test ederek karşılaştırmalı bir rapor sunmak.