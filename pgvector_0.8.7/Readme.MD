# pgvector 0.8.7 – PostgreSQL 19 (Windows x64)

## Bilgiler

- pgvector sürümü: 0.8.7
- PostgreSQL sürümü: 19
- Platform: Windows x64
- Derleyici: MSVC 14.52
- Kurulum türü: Kaynak koddan derlenmiş

## Dosya Yapısı

```text
pgvector-0.8.7/
├── lib/
│   └── vector.dll
└── share/
    └── extension/
        ├── vector.control
        ├── vector--0.1.0--0.1.1.sql
        ├── ...
        └── vector--0.8.7.sql
```

## Kurulum

### 1. PostgreSQL Kurulum Klasörünü Bul

Örnek PostgreSQL 19 kurulum yolu:

```text
C:\Program Files\PostgreSQL\19
```

### 2. Dosyaları Kopyala

Yönetici izinleriyle aşağıdaki dosyaları ilgili klasörlere kopyala:

| Kaynak | Hedef |
|---|---|
| `lib\vector.dll` | `C:\Program Files\PostgreSQL\19\lib` |
| `share\extension\vector.control` | `C:\Program Files\PostgreSQL\19\share\extension` |
| `share\extension\vector--*.sql` | `C:\Program Files\PostgreSQL\19\share\extension` |

Mevcut dosyaların üzerine yazılması gerekiyorsa önce yedek al.

### 3. PostgreSQL Servisini Yeniden Başlat

Windows Hizmetleri üzerinden PostgreSQL 19 servisini yeniden başlat.

### 4. Veritabanında Eklentiyi Etkinleştir

pgAdmin 4 üzerinden kullanmak istediğin veritabanına bağlan ve Query Tool'da çalıştır:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 5. Kurulumu Doğrula

```sql
SELECT extversion
FROM pg_extension
WHERE extname = 'vector';
```

Beklenen sonuç:

```text
0.8.7
```

### 6. Çalışma Testi

```sql
CREATE TABLE vector_test (
    id BIGSERIAL PRIMARY KEY,
    embedding VECTOR(3)
);

INSERT INTO vector_test (embedding)
VALUES ('[1,2,3]');

SELECT 1 - (embedding <=> '[1,2,4]') AS similarity
FROM vector_test;
```

Sonuç dönüyorsa pgvector başarıyla çalışıyor demektir.

## Önemli Notlar

- Bu derleme PostgreSQL 19 x64 ve Windows içindir.
- Başka PostgreSQL ana sürümlerinde veya farklı mimarilerde uyumluluk garanti edilmez.
- `CREATE EXTENSION` her veritabanı için ayrı çalıştırılmalıdır.
- `.h` başlık dosyaları normal SQL kullanımı için gerekli değildir.
- Bu yedek pgvector eklenti dosyalarını içerir; veritabanı verilerini içermez.
- PostgreSQL'in ilgili sunucu sürümü ve mimarisiyle uyumlu DLL kullanılmalıdır.
