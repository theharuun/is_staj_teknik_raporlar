# Staj Günlüğü - 10. Hafta: Hibrit RAG Mimarisi Tasarımı ve Stratejik Veri Optimizasyonları

Onuncu haftam, şirketin yeni nesil yapay zeka asistanı projesinin temel mimarisini (Sistem Çekirdeği) tasarladığım, teknik spesifikasyon dokümanlarını hazırladığım ve uçtan uca test senaryolarını kurguladığım stratejik bir hafta oldu. Bu süreç, projenin kavramsal aşamadan çıkarılıp, net mühendislik standartları olan kurumsal bir ürüne dönüştürülmesini sağladı.

###  Odak Alan 1: Niyet Odaklı Hibrit RAG (Intent-Aware Hybrid RAG) Mimarisi

Geleneksel anahtar kelime tabanlı arama sistemlerinin, kullanıcının soyut niyetlerini anlama konusundaki yapısal kısıtlamalarını aşmak amacıyla "Niyet Odaklı Hibrit Arama" mimarisini tasarladım.

* **Çift Aşamalı Sorgu Yaklaşımı (Dual-Stage Search):** Sistemin, yalnızca semantik arama yapmak yerine deterministik filtrelerle vektör zekasını birleştiren bir yapıda çalışması tasarlandı:
* *Kural Tabanlı Kesin Filtreleme:* Bütçe, marka veya stok gibi kesin sınırları olan verilerin SQL tabanlı algoritmalarla anlık ve hatasız elenmesi.
* *Semantik Benzerlik (Vector Search):* Kullanıcının soyut tariflerini ("akıcı performans", "canlı renkler") matematiksel benzerlik algoritmaları üzerinden değerlendirerek en uygun bağlamın bulunması.


* **Modüler Çekirdek Bileşenleri:** Sistem; sohbet bağlamını koruyan "Bağlam Yönlendiricisi" (Context Router), soyut istekleri teknik gereksinimlere çeviren "Muhakeme Motoru" (Reasoning Engine), hibrit filtrelemeyi yapan "Getirici" (Retriever) ve nihai çıktıyı üreten "Üretici" (Generator) olmak üzere dört ana modüle ayrıldı.

###  Odak Alan 2: Veri Katmanlandırması ve Stratejik Mimari Kararlar (Pivot)

Tasarım aşamasında, verilerin kullanım amaçlarına göre çok katmanlı (Tier System) bir yapıda sınıflandırılması sağlandı ve kaynak optimizasyonu adına kritik bir stratejik karar alındı:

* **Stratejik Veri Pivotu:** İlk mimari tasarımda, ürünlerin performans metrikleri için harici global veri kaynaklarına entegre olunması planlanmıştı. Ancak yapılan analizler, bu entegrasyonun eşleşme oranlarının düşük kalacağını ve dışa bağımlılık yaratacağını gösterdi.
* **Algoritmik Çözüm:** Bu darboğazı aşmak için stratejik bir mimari değişikliğe (Pivot) gidildi. Dış kaynaklar yerine, sistemdeki mevcut teknik meta veriler ve kurumsal fiyatlama algoritmaları harmanlanarak, ürünleri otomatik olarak "Fiyat/Performans" veya "Premium" gibi segmentlere ayıran dahili bir skorlama algoritması geliştirildi. Bu sayede, sıfır dış entegrasyon maliyetiyle tam veri kapsayıcılığı sağlandı.

###  Odak Alan 3: Gelecek Vizyonu ve "Çift Beyin" (Dual Brain) Yaklaşımı

Uygulamanın ölçeklenebilirliğini artırmak için sistem, işlevsel olarak iki ayrı ana modüle (Çift Beyin) bölündü:

* **Satış Öncesi (Pre-Sales) Modülü:** Kullanıcı gereksinimlerini analiz ederek ürün önerme, açıklama ve bağlamsal karşılaştırma işlemlerini yürütür.
* **Satış Sonrası Destek (Post-Sales) Modülü:** Ürünlerin kullanım kılavuzları ve teknik dokümantasyonları üzerinden beslenerek, kullanıcılara sorun giderme ve kullanım desteği sunacak şekilde planlandı.

###  Odak Alan 4: Kurumsal Raporlama Otomasyonları

Yoğun mimari tasarım süreçlerinin yanı sıra, operasyonel talepleri karşılamaya devam ettim. İş Geliştirme departmanı için hazırlanan, veritabanından dinamik olarak beslenen ve periyodik aralıklarla kurumsal şablonlarda (Excel) otomatik raporlar üreterek ilgili yöneticilere dağıtan veri boru hattı (data pipeline) canlıya alındı.

---

**Haftalık Kazanımlar ve Anahtar Öğrenimler**

| Kazanım Alanı | Açıklama ve Teknik Detay |
| --- | --- |
| **Hibrit RAG Mimarisi** | Deterministik (kural tabanlı) filtreleme ile semantik (anlamsal) vektör aramasını birleştiren ileri düzey sistem mimarisi tasarımı. |
| **Mühendislik ve Kaynak Optimizasyonu (Pivot)** | Dış kaynak entegrasyonlarının verimsiz olduğu durumlarda, dahili algoritmalarla veri üreterek (skorlama) stratejik ve maliyet-etkin mimari kararlar alma becerisi. |
| **Ölçeklenebilir Sistem Tasarımı** | Kurumsal AI asistanını "Satış Öncesi" ve "Destek" olmak üzere iki farklı anlamsal uzaya (Dual Brain) bölerek gelecekteki modüler yapıyı kurgulama. |
| **Operasyonel Çeviklik** | Uzun vadeli AR-GE ve mimari planlamalar yürütülürken, eşzamanlı olarak iş birimlerinin acil raporlama/otomasyon ihtiyaçlarını üretim ortamında karşılama yetkinliği. |