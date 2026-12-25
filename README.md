# 🎯 Entity Attribute Value (EAV) / Dynamic Table Structure (DTS)

Küçük tanım tablolarınızı tek tek açmak yerine üç tabloda toplayan bir SQL Server yapısı.

![Küçük tabloların üç tabloda toplanması](docs/images/kucuk-tablolar.gif)

## 📚 İçindekiler
- [Neden kullanmalıyım?](#neden-kullanmalıyım)
- [Hangi tablolar uygun?](#hangi-tablolar-uygun)
- [Mimari yapı](#mimari-yapı)
- [Kurulum](#kurulum)
- [Kullanım](#kullanım)
- [Veri sorgulama](#veri-sorgulama)
- [Prosedürler](#prosedürler)
- [Performans](#performans)
- [Yazılar](#yazılar)
- [Lisans](#lisans)

## Neden kullanmalıyım?

İptal nedenleri, kargo tipleri, para birimleri, roller, ayarlar… Her birinde birkaç yüz satır bile yoktur, yine de her biri ayrı tablo, ayrı script ve ayrı ekran ister. DynamicTable yapısında hepsi aynı üç tabloda durur. Yeni bir tablo ya da kolon eklemek için şemaya dokunmazsınız.

Aynı veriyi 500 ayrı tabloda ve tek EAV yapısında tutup karşılaştırdık:

![500 tablo ile EAV karşılaştırması](docs/images/veritabani-yuku.png)

| | Klasik tablo | DynamicTable |
|---|---|---|
| Yeni tablo veya kolon | `CREATE TABLE`, `ALTER TABLE` | Prosedür çağrısı |
| Sorgu | Doğrudan SQL | Prosedür veya pivot sorgusu |
| Foreign key | Verilebilir | EAV'deki kayda verilemez |
| Büyük veride filtre | Hızlı | Yavaş |

## Hangi tablolar uygun?

Durum kodları, nedenler, tipler, ayarlar, dinamik form alanları ve kullanıcının kendi tanımladığı listeler için uygundur. Büyüyecek ve sık filtrelenecek tabloları klasik yapıda bırakın.

![Bu tablo EAV'ye girer mi?](docs/images/hangi-tablo.png)

## Mimari yapı

| Tablo | Ne tutar? | Öne çıkan kolonlar |
|---|---|---|
| `DynamicTable` | Tablo adları | `TableId`, `TableName`, `IsActive`, `CreateDate`, `UpdateDate` |
| `DynamicColumn` | Kolon tanımları | `ColumnId`, `TableId`, `ColumnName`, `ColumnType`, `IsRequired`, `Description` |
| `DynamicValue` | Bütün değerler | `ValueId`, `TableId`, `ColumnId`, `RowId`, `StringValue`, `IntegerValue`, `DecimalValue`, `DateValue` |

![Mimari](docs/images/eav_schema.png)

## Kurulum

Prosedürler `TRIM` ve `CREATE OR ALTER` kullandığı için SQL Server 2017 veya üzeri gerekir.

1. `scripts/create_database.sql` dosyasını çalıştırın. `EAV` veritabanını, tabloları, indeksleri ve trigger'ları oluşturur.
2. `EAV` veritabanı seçiliyken `procedures` klasöründeki dosyaları çalıştırın:
   - `sp_CreateDynamicTable.sql`
   - `sp_AddDynamicColumn.sql`
   - `sp_AddDynamicValue.sql`
   - `sp_GetDynamicData.sql`
   - `sp_GetTableDesign.sql`
3. İsterseniz `sample_data` klasöründeki örnek verileri yükleyin.

### Daha önce kurduysanız

Aralık 2026'da `DynamicValue` tablosunun indeksi değişti. Kurulum dosyası var olan tabloya dokunmadığı için indeksi kendiniz yenileyin:

```sql
DROP INDEX IX_DynamicValue_TableId ON DynamicValue;

CREATE INDEX IX_DynamicValue_TableId
    ON DynamicValue(TableId, RowId, ColumnId)
    INCLUDE (StringValue, IntegerValue, DecimalValue, DateValue, IsActive);
```

## Kullanım

![Dört adımda yeni bir tablo](docs/images/kullanim.gif)

```sql
-- 1. Tabloyu aç
EXEC sp_CreateDynamicTable 'IptalNedeni';

-- 2. Kolonları ekle (STRING, INTEGER, DECIMAL, DATE)
EXEC sp_AddDynamicColumn 'IptalNedeni', 'Kod', 'STRING', 1, N'Neden kodu';
EXEC sp_AddDynamicColumn 'IptalNedeni', 'Aciklama', 'STRING', 1, N'Ekranda görünen metin';

-- 3. Veriyi yaz
EXEC sp_AddDynamicValue 'IptalNedeni', 'Kod', 1, 'STOK_YOK';
EXEC sp_AddDynamicValue 'IptalNedeni', 'Aciklama', 1, N'Stokta kalmadı';

-- 4. Tablo gibi oku
EXEC sp_GetDynamicData 'IptalNedeni';
```

Türkçe karakter içeren metinlerin başına `N` koyun. Koymazsanız veritabanının harf düzenine göre `ı`, `ş`, `ğ` gibi harfler değişebilir.

## Veri sorgulama

`@Where` ve `@OrderBy`, prosedürün içindeki sorguya eklenir. Bu yüzden kolon adını doğrudan yazamazsınız, `dc2.ColumnName` ile kolonu, `dv2` ile değerini belirtirsiniz.

```sql
-- Fiyatı 5000'den büyük ürünler
EXEC sp_GetDynamicData
    @TableName = 'Products',
    @Where = 'dc2.ColumnName = ''Price'' AND dv2.DecimalValue > 5000';

-- Stoğu 50'den az ürünler, ada göre sıralı
EXEC sp_GetDynamicData
    @TableName = 'Products',
    @Where = 'dc2.ColumnName = ''Stock'' AND dv2.IntegerValue < 50',
    @OrderBy = 'MAX(CASE WHEN dc.ColumnName = ''ProductName'' THEN dv.StringValue END)';

-- Apple ürünleri, pahalıdan ucuza
EXEC sp_GetDynamicData
    @TableName = 'Products',
    @Where = 'dc2.ColumnName = ''Brand'' AND dv2.StringValue = ''Apple''',
    @OrderBy = 'MAX(CASE WHEN dc.ColumnName = ''Price'' THEN dv.DecimalValue END) DESC';
```

`@Where` tek bir özelliği filtreler. Marka ve fiyat gibi iki özelliği birlikte filtrelemek için sorguyu kendiniz yazın:

```sql
SELECT dv.RowId,
       MAX(CASE WHEN dc.ColumnName = 'ProductName' THEN dv.StringValue END) AS ProductName,
       MAX(CASE WHEN dc.ColumnName = 'Price' THEN dv.DecimalValue END) AS Price
FROM DynamicTable t
JOIN DynamicValue dv ON dv.TableId = t.TableId AND dv.IsActive = 1
JOIN DynamicColumn dc ON dc.ColumnId = dv.ColumnId
WHERE t.TableName = 'Products'
GROUP BY dv.RowId
HAVING MAX(CASE WHEN dc.ColumnName = 'Brand' THEN dv.StringValue END) = 'Apple'
   AND MAX(CASE WHEN dc.ColumnName = 'Price' THEN dv.DecimalValue END) > 30000
ORDER BY Price DESC;
```

> ⚠️ `@Where` ve `@OrderBy` SQL metnine olduğu gibi eklenir. Kullanıcıdan gelen değeri bu parametrelere vermeyin.

![Örnek veriler](docs/images/data.png)

## Prosedürler

| Prosedür | Ne yapar? | Örnek |
|---|---|---|
| `sp_CreateDynamicTable` | Yeni tablo tanımlar | `EXEC sp_CreateDynamicTable 'Products'` |
| `sp_AddDynamicColumn` | Kolon ekler | `EXEC sp_AddDynamicColumn 'Products', 'Price', 'DECIMAL', 1, 'Fiyat'` |
| `sp_AddDynamicValue` | Değer yazar | `EXEC sp_AddDynamicValue 'Products', 'Price', 1, 64999.99` |
| `sp_GetDynamicData` | Verileri tablo gibi getirir | `EXEC sp_GetDynamicData 'Products'` |
| `sp_GetTableDesign` | Tablonun yapısını gösterir | `EXEC sp_GetTableDesign 'Products'` |

![Tablo yapısı](docs/images/table_design.png)

## Performans

Aynı yapıya 10'dan 500'e kadar küçük tablo koyup 200 satırlık bir listenin okunma süresini ölçtük.

![SQL Server'da indeks karşılaştırması](docs/images/sqlserver-indeks.png)

| Tablo sayısı | 10 | 100 | 200 | 500 |
|---|---|---|---|---|
| İlk indeks | 2,9 ms | 9,6 ms | 16,1 ms | 3,6 ms |
| Şu anki indeks | 2,7 ms | 3,4 ms | 3,5 ms | 3,4 ms |
| Şu anki indeks ve `NVARCHAR(4000)` | 2,4 ms | 2,5 ms | 2,2 ms | 2,3 ms |
| Klasik tablo | 0,2 ms | 0,2 ms | 0,2 ms | 0,1 ms |

Grafikteki "yeni indeks" çizgisi son EAV satırına, yani `StringValue` alanının da `NVARCHAR(4000)` yapıldığı duruma ait. 4.000 karakterden uzun metin saklamıyorsanız siz de değiştirebilirsiniz:

```sql
DROP INDEX IX_DynamicValue_TableId ON DynamicValue;
DROP INDEX IX_DynamicValue_ColumnId ON DynamicValue;

ALTER TABLE DynamicValue ALTER COLUMN StringValue NVARCHAR(4000) NULL;

CREATE INDEX IX_DynamicValue_TableId
    ON DynamicValue(TableId, RowId, ColumnId)
    INCLUDE (StringValue, IntegerValue, DecimalValue, DateValue, IsActive);
CREATE INDEX IX_DynamicValue_ColumnId
    ON DynamicValue(ColumnId)
    INCLUDE (StringValue, DecimalValue, IntegerValue, DateValue, IsActive);
```

Tek bir tablo 5.000 satıra ulaştığında bu değişiklik listeyi 275 ms'den 33 ms'ye indirdi.

Ölçümü SQL Server 2022 ile, bir MacBook'ta Docker içinde öykünmeyle yaptık. Kendi sunucunuzda süreler farklı çıkar, satırları birbirine göre okuyun.

### Büyük veride neden yavaşlıyor?

Marka bir satırda, fiyat başka bir satırda durduğu için veritabanı ikisini kapsayan bir indeks kullanamaz. Aşağıdaki animasyon 100 bin üründe aynı filtrenin iki yapıda nasıl çalıştığını gösteriyor. Sayfa sayıları PostgreSQL ölçümünden.

![Klasik tablo ve EAV aynı filtreyi nasıl çalıştırıyor](docs/images/buyuk-veri-filtre.gif)

## Yazılar

- [500 Küçük Tabloyu 3 Tabloda Toplamak: EAV Ne Kadar Yavaşlatıyor?](https://medium.com/p/7f72b162c8aa) (Aralık 2026)
- [Veritabanında Entity Attribute Value (EAV) / Dynamic Table Structure (DTS)](https://medium.com/p/e854da11c90c) (Ocak 2025)

## Lisans

MIT License. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
