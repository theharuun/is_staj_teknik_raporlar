# Staj Günlüğü - 4. Hafta: Doğal Dil İşleme (NLP) Optimizasyonları ve Performans Değerlendirme Altyapısı

Dördüncü staj haftam; yapay zeka ve bilgi çıkarımı süreçlerinde karşılaşılan anlamsal karmaşıklıkları çözmeye, büyük dil modellerinin (LLM) kurumsal altyapı ihtiyaçlarını analiz etmeye ve kaynak fizibilitesi raporlamalarına odaklandığım yüksek teknik derinliğe sahip bir dönem oldu.

###  Odak Alan 1: Bilgi Retrieval (RAG) Süreçlerinde Anlamsal Kararlılık ve Metin Optimizasyonu

Yapay zeka tabanlı bilgi üretim ve soru-cevap sistemimizin çıktı kalitesini en üst seviyeye çıkarmak adına dilbilimsel ve anlamsal optimizasyonlar üzerine çalıştım.

* **Anlamsal Atıf Sorunlarının Tespiti:** Üretilen metinlerin ve soruların kaynak dökümanlardan bağımsız olarak da net bir anlam ifade edebilmesi için metin içi zamir ve işaret sıfatlarının bağlam dışına çıktığında yarattığı anlamsal belirsizlikleri inceledim. Literatürde "Atıf Çözümleme" (Anaphora Resolution) olarak bilinen bu problemin, özellikle Türkçe gibi morfolojik olarak zengin dillerde hazır kütüphanelerle doğrudan çözülemediğini gözlemledim.
* **Bağlamsal Prompt Mühendisliği:** Hazır paket çözümlerin dil desteği kısıtlamalarını aşmak adına, yapay zeka modellerinin girdi (prompt) mimarisini optimize ettim. Modellerin metin üretirken bağlamı kaybetmemesi için dinamik isimlendirme ve referans yönetim stratejileri geliştirdim. Bu sayede, herhangi bir dış kütüphaneye bağımlı kalmadan, modelin kendi üretken kapasitesini kullanarak metin kalitesini ve anlamsal kararlılığını artırmayı başardım.

###  Odak Alan 2: Büyük Dil Modellerinde (LLM) Performans Kıyaslama (Benchmarking) ve Fizibilite

Kurumsal süreçlerde konumlandırılabilecek alternatif büyük dil modellerinin verimlilik, hız ve kapasite kriterlerini objektif standartlarda ölçümlemek adına araştırma ve test süreçleri yürüttüm.

* **Performans Değerlendirme Standartları:** Yapay zeka modellerinin çıkarım (inference) performanslarını, yanıt gecikmelerini ve kaynak tüketimlerini standartlaştırmak amacıyla kullanılan gelişmiş altyapıları ve metodolojileri inceledim.
* **Donanım ve Donanım Kaynağı Fizibilitesi:** Farklı ölçeklerdeki modellerin çalışabilmesi için gerekli olan donanım (GPU) ve bellek gereksinimlerini test ortamlarında analiz ettim. Kısıtlı donanım kaynaklarında karşılaşılan ölçeklenme sınırlarını ve bellek darboğazlarını deneyimleyerek, mevcut kurumsal altyapıyla hangi ölçekteki modellerin verimli çalışabileceğine dair detaylı bir fizibilite raporu hazırladım. Bu çalışma, teorik model başarısının kurumsal donanım maliyetleri ve kaynak sınırlarıyla dengelenmesi noktasında önemli bir vizyon kazandırdı.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **NLP & Metin Optimizasyonu** | Türkçe dil yapısına özgü anlamsal atıf problemlerini, ileri düzey prompt mühendisliği ve dinamik referans yönetimiyle sistem dışından çözme becerisi kazanıldı. |
| **Performans Analizi (Benchmarking)** | Büyük dil modellerinin kurumsal standartlarda hız, verimlilik ve kaynak tüketim metriklerinin nasıl ölçümleneceği ve kıyaslanacağı öğrenildi. |
| **Altyapı ve Fizibilite Raporlama** | Yapay zeka modellerinin donanım gereksinimleri analiz edilerek, kaynak kısıtları doğrultusunda operasyonel yapılabilirlik (fizibilite) raporları hazırlama yetkinliği geliştirildi. |
| **Çevik Odak Yönetimi** | Proje ihtiyaçları doğrultusunda rutin görevlerden mimari ve altyapısal önceliğe sahip kritik projelere hızla adapte olabilme esnekliği gösterildi. |