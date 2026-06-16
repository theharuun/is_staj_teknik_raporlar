# Staj Günlüğü - 1. Hafta: Otomasyon Mimarisine Giriş ve Yapay Zeka Çözümleri

**Giriş ve Kurulum: İş Akışı (Workflow) Optimizasyonu**

Stajımın ilk haftası, şirketimizin temel hedeflerini, operasyonel süreçlerini ve pazardaki konumunu analiz ederek geçti. Hızlı bir adaptasyon sürecinin ardından, operasyonel verimliliği artırmak amacıyla Yapay Zeka Destekli Otomasyon Çözümleri ve veri mimarileri geliştirmek üzere çalışmalara başladım.

İş akışlarını modernize etmek ve manuel süreçleri otonom hale getirmek için seçilen entegrasyon platformunun kurulumunu gerçekleştirdim. Platformun temel çalışma prensiplerini ve veri düğümleri (node) arasındaki ilişkiyi kavradıktan sonra, e-ticaret operasyonlarına değer katacak ilk tasarımlarımı hayata geçirmeye başladım.

**Proje 1: AI Destekli Etkileşimli Bilgi Botu**

**Amaç:** Belirlenen veri kaynaklarından bilgi çekerek, kullanıcıların doğal dil ile yönelttiği sorulara anlamlı ve bağlamsal yanıtlar üreten bir yapay zeka asistanı (chatbot) mimarisi kurgulamak.

* **Güvenli Haberleşme ve API Entegrasyonu:** Harici mesajlaşma servisleri ile şirket içi sistemler arasındaki iletişimi sağlamak adına güvenli ağ yapılandırmaları ve tünelleme prensipleri üzerine çalıştım. Servislerin gerektirdiği güvenlik protokollerini kurumsal standartlarda entegre ettim.
* **Veri Kaynağı Bağlantısı ve Yetkilendirme (Authentication):** Botun besleneceği bulut tabanlı veri servislerine güvenli erişim sağlamak için modern kimlik doğrulama standartlarını (OAuth2) kullanarak bağlantı mimarisini tasarladım.
* **Arama Algoritması ve Metin İşleme:** Kullanıcı girdisi ile veritabanındaki kayıtları eşleştirmek için bulanık arama (Fuzzy Matching) algoritmalarından yararlandım. Bu sayede yazım hataları veya varyasyonlar olsa dahi doğru bilgiye erişimi sağlayan esnek bir eşleştirme mantığı geliştirdim.
* **Yapay Zeka (LLM) Entegrasyonu:** Arama sonuçlarını ve kullanıcı girdisini, yapılandırılmış sistem mesajlarıyla (prompt engineering) birlikte büyük dil modeline aktararak, teknik verinin doğal ve profesyonel bir sohbet formatında kullanıcıya sunulmasını sağladım.

**Proje 2: Veri Boru Hattı (Data Pipeline) ve Öneri Sistemi Tasarımı**

**Amaç:** Çeşitli veri kaynaklarından sağlanan güncel bilgileri işleyerek, anlamlı içgörülere ve ürün önerilerine dönüştürecek bir veri boru hattı inşa etmek.

* **Dinamik Veri Akışlarının Analizi:** Modern web mimarilerindeki dinamik veri yükleme sistemlerini analiz ettim. Bu analizler doğrultusunda, dış veri kaynaklarından düzenli ve sürdürülebilir veri akışı sağlayacak entegrasyon yöntemleri geliştirdim.
* **Veri İşleme ve Otomasyon Döngüsü:** Sisteme akan verileri anlamlı metrikler üzerinden filtreleyen, mevcut kayıtlarla karşılaştıran ve sadece katma değerli bilgiyi veri ambarına dahil eden otonom bir iş akışı döngüsü kurguladım.
* **İleriye Yönelik Mimari Vizyonu:** Mevcut sistemin gelecekte RAG (Retrieval-Augmented Generation) mimarilerine entegre edilebilmesi için teorik altyapıyı hazırladım. Bu sayede sayısal verilerin ötesinde, metinsel bağlamların da (context) analiz edilerek daha nitelikli öneri sistemleri geliştirilmesinin önünü açtım.

**Haftalık Kazanımlar:**

* Güvenli API haberleşmesi, ağ yapılandırmaları ve modern yetkilendirme (Authentication) protokolleri konusunda operasyonel tecrübe edinildi.
* Bulanık eşleştirme (Fuzzy Matching) algoritmaları ile veri analizi ve arama optimizasyonu süreçlerinde aktif rol alındı.
* Büyük dil modellerinin (LLM) otomasyon süreçlerine entegrasyonu ve prompt yönetimi konularında yetkinlik kazanıldı.
* Veri mühendisliği perspektifiyle, dinamik veri çekme ve boru hattı (pipeline) kurgulama yetenekleri geliştirildi.
