# CSE 332 — Software Engineering · Ders Bilgileri

- **Üniversite / Bölüm:** Akdeniz Üniversitesi · Bilgisayar Mühendisliği (3. Sınıf Zorunlu Ders)
- **Öğretim Üyesi:** Prof. Dr. Ümit Deniz Uluşar (`umitulusar@gmail.com`)
- **Araştırma Görevlisi:** Taha Yiğit Alkan (`yigitalkan@akdeniz.edu.tr`)
- **Etkileşimli Ders Sayfası:** [akdenizos.org/lec/cse-332/](https://akdenizos.org/lec/cse-332/)

## Değerlendirme (Ch01 Slaytlarına Göre)

| Bileşen | Ağırlık |
|---|---:|
| Ödevler, Sunum, Quiz ve Dönem Projesi (SRS / HW1–HW2) | %30 |
| Devam (Attendance) | %5 |
| Vize (Midterm · Ch01–Ch06) | %25 |
| Final (Ch07–Ch10 + Dağıtık Sistemler & SaaS) | %40 |

> **Sunum Ödevi (Presentation Homework):** Her öğrenci belirlenen ileri yazılım mühendisliği konusunda (örn. Policy-as-Code, Cloud-Native, DevOps, AI-driven SE) İngilizce 5 dakikalık (5–8 slayt) sunum hazırlar. Yönerge: [`assignments/presentation/instructions.md`](assignments/presentation/instructions.md).
> **Dönem Projesi (Term Project):** Takım halinde SRS (Software Requirements Specification — HW1 & HW2) belgesi ve sistem modelleri hazırlanır. Şablon ve örnekler: [`assignments/term-project/`](assignments/term-project/).

## Müfredat ve Ders Haritası (Ian Sommerville — Software Engineering)

| # | Konu | Bölüm (Slayt) | Etkileşimli Ders | Sınav |
|---:|---|---|---|---|
| 1 | Yazılım Mühendisliğine Giriş ve Süreç Modelleri | Ch01–Ch02 | `se-foundations-and-processes` | Vize |
| 2 | Çevik Geliştirme (Agile), XP ve Scrum | Ch03 | `agile-and-scrum` | Vize |
| 3 | Gereksinim Mühendisliği (Requirements Engineering) | Ch04 | `requirements-engineering` | Vize |
| 4 | Sistem Modelleme ve UML Diyagramları | Ch05 | `system-modeling-uml` | Vize |
| 5 | Mimari Tasarım ve Uygulama Mimarileri | Ch06 | `architectural-design` | Vize |
| 6 | Tasarım Desenleri ve Gerçekleştirim | Ch07 | `design-and-implementation` | Final |
| 7 | Yazılım Testi, TDD ve Doğrulama | Ch08 | `software-testing` | Final |
| 8 | Yazılım Evrimi, Bakım ve Güvenilir Sistemler (+ Dağıtık/SaaS) | Ch09–Ch10 | `evolution-and-dependability` | Final |

## Temel Ders Kitapları ve Referanslar

1. **Ian Sommerville**, *Software Engineering* — [`resources/books/sommerville-software-engineering.pdf`](resources/books/sommerville-software-engineering.pdf)
2. **Stephen R. Schach**, *Object-Oriented and Classical Software Engineering* (8th Ed., 2012) — [`resources/books/schach-object-oriented-classical-se-8e.pdf`](resources/books/schach-object-oriented-classical-se-8e.pdf)
3. **Steve "ardalis" Smith (Microsoft)**, *Architecting Modern Web Applications with ASP.NET Core and Azure* (v8.0) — [`resources/books/architecting-modern-web-applications-aspnet-core-azure.pdf`](resources/books/architecting-modern-web-applications-aspnet-core-azure.pdf)

## Vaka Çalışmaları (Sommerville Case Studies)

- **Mentcare (Mental Health Care System):** Hasta kayıt yönetimi, gizlilik (privacy) ve güvenlik/emniyet (safety) gereksinimleri, katmanlı bilgi sistemi mimarisi ve gereksinim tabanlı test senaryoları.
- **Wilderness Weather Station:** Gömülü sistem bağlam (context) modeli, UML etkileşim/durum diyagramları ve nesne yönelimli tasarım.
- **Insulin Pump Control System:** Emniyet-kritik (safety-critical) veri akışı aktivite diyagramları ve güvenilir süreç tasarımı.
- **iLearn:** Servis yönelimli dijital öğrenme ortamı ve senaryo tabanlı gereksinim toplama.

## Çevik Manifesto (Agile Manifesto)

### 4 Temel Değer
- **Individuals and interactions** over processes and tools
- **Working software** over comprehensive documentation
- **Customer collaboration** over contract negotiation
- **Responding to change** over following a plan

### 12 İlke Özeti
1. Erken ve sürekli değerli yazılım teslimiyle müşteri memnuniyeti.
2. Geliştirmenin geç aşamalarında bile değişen gereksinimleri karşılamak.
3. Çalışan yazılımı sık aralıklarla (haftalar içinde) teslim etmek.
4. İş birimleri ile geliştiricilerin proje boyunca her gün birlikte çalışması.
5. Motive bireyler etrafında projeler kurmak ve onlara güvenmek.
6. En verimli iletişim yolu yüz yüze konuşmadır.
7. İlerlemenin birincil ölçütü çalışan yazılımdır.
8. Sürdürülebilir gelişim temposu (sustainable pace).
9. Teknik mükemmelliğe ve iyi tasarıma sürekli dikkat.
10. Sadelik — yapılmayacak işi en üst düzeye çıkarma sanatı.
11. En iyi mimari ve tasarımlar kendi kendini organize eden takımlardan çıkar.
12. Düzenli aralıklarla geriye bakıp süreci iyileştirmek (retrospective).

## Terimler Sözlüğü (EN → TR)

| İngilizce Terim | Türkçe Karşılığı / Kısa Anlamı |
|---|---|
| **Verification vs. Validation** | Doğrulama (*ürünü doğru mu yapıyoruz?*) vs. Geçerleme (*doğru ürünü mü yapıyoruz?*) |
| **Waterfall Model** | Şelale modeli — plan odaklı, sıralı fazlar |
| **Incremental Development** | Artımlı geliştirme — belirtim, geliştirme ve doğrulamanın iç içe geçmesi |
| **Product Backlog / Velocity** | Ürün iş listesi / Takımın tek sprint'te tamamlayabildiği iş hacmi |
| **Functional / Non-Functional Requirement** | İşlevsel (ne yapar) / İşlevsel olmayan (hız, güvenlik, güvenilirlik kısıtları) |
| **Equivalence Partitioning** | Denklik bölümü — aynı davranışlı girdi sınıflarından temsili test seçimi |
| **Regression Testing** | Gerileme testi — yeni değişikliğin eski çalışan kodu bozmadığını doğrulama |
| **Reengineering vs. Refactoring** | Yeniden mühendislik (eski sistemi araçlarla yapılandırma) vs. Refaktörleme (sürekli önleyici iyileştirme) |
| **Redundancy vs. Diversity** | Yedeklilik (aynı bileşenin kopyası) vs. Çeşitlilik (ortak-mod hatasını önlemek için farklı gerçekleştirimler) |
| **Multi-tenancy (SaaS)** | Çok kiracılık — tek yazılım örneğinin her kuruma kendi sistemi gibi izole sunulması |
