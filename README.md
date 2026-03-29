Proje: NKatmanliMimari
- Hedef platform
  - .NET Framework 4.7.2
  - C# dil sürümü: 7.3
  - UI: WinForms

- Katmanlar ve sorumluluklar
  - Presentation (WinForms)
    - `Form1.cs` — Kullanıcı arayüzü; `BtnListele_Click` içinde `LogicPersonel.LLPersonelListesi()` çağrılır ve sonuç `dataGridView1`'e atanır.
    - `Program.cs` — Uygulama başlangıcı.
  - LogicLayer
    - `LogicPersonel` sınıfı
      - `public static List<EntityPersonel> LLPersonelListesi()` — Veri erişim katmanındaki `DALPersonel.PersonelListesi()` metodunu çağırır.
  - DataAccessLayer
    - `Baglanti` sınıfı
      - `public static SqlConnection bgl` — Statik bağlantı örneği (projede mevcut). Not: üretimde statik bağlantı önerilmez.
    - `DALPersonel` sınıfı
      - `public static List<EntityPersonel> PersonelListesi()` — `SELECT * FROM Tbl_Bilgi` sorgusunu çalıştırır; `SqlCommand`, `SqlDataReader` ile `EntityPersonel` listesi oluşturur.
  - EntityLayer
    - `EntityPersonel` — Personel modeli (ID, Ad, Soyad, Sehir, Gorev, Maas).

- Kritik dosyalar
  - `DataAccessLayer/Baglanti.cs`
  - `DataAccessLayer/DALPersonel.cs`
  - `LogicLayer/LogicPersonel.cs`
  - `EntityLayer/EntityPersonel.cs`
  - `Form1.cs`, `Program.cs`

- Derleme & Çalıştırma
  - Visual Studio ile açın, hedef framework `.NET Framework 4.7.2` olarak ayarlayın.
  - Projeyi derleyin ve çalıştırın.
  - Veritabanı bağlantı dizesini proje ortamınıza uygun şekilde yapılandırın. 

- Veritabanı tabloları ve alan yapıları
  - Veritabanı adı (örnek): `DbPersonel`
  - `dbo.Tbl_Departman`
    - `ID` — `int`, NOT NULL (PK)
    - `Ad` — `varchar(20)`
    - `Aciklama` — `varchar(250)`, NULLABLE
  - `dbo.Tbl_Bilgi`
    - `ID` — `int`, NOT NULL (PK)
    - `Ad` — `varchar(20)`
    - `Soyad` — `varchar(20)`
    - `Sehir` — `varchar(20)`
    - `Gorev` — `varchar(20)`
    - `Maas` — `smallint`, NOT NULL


- Dosya-işlev haritası
  - `DataAccessLayer.DALPersonel.PersonelListesi()` : List<EntityPersonel>
  - `DataAccessLayer.Baglanti.bgl` : SqlConnection (statik)
  - `LogicLayer.LogicPersonel.LLPersonelListesi()` : List<EntityPersonel>
  - `Form1.BtnListele_Click` : UI -> veri çağırma -> grid bind



