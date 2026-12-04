# Tigon Project · Proje C: Veriden Sunum

DEÜ YBST'nin düzenlediği teknik gezide Tigon Project firması üç proje geliştirme fikri sundu. Bu repo, aralarından seçtiğimiz **Proje C**'nin çalışmasını içeriyor: verilen satış veri setini analiz edip işletme sahibine bulgular ve öneri sunmak.

## Ekip

- Beren Arda Mavituna
- Rahman Dündar
- Baran Karasu

## Görev

<img src="gorsel/gorev-c.jpeg" alt="Tigon Project sunumundaki Görev C slaytı: Veriden sunum" width="480">

**Müşteri:** Kafe zinciri sahibi

> “Üç şubem var ama hangisi iyi gidiyor, en yoğun ne zaman oluyoruz, neyi çok satıyoruz bilmiyorum. Elimde sadece satış kayıtları var. Bu veriden ne öğrendiğinizi bana anlatın; bir de ne yapmamı önerirsiniz?”

**Teslim:** 3 bulgu, 1 öneri ve kullanılan promptlar.

**Veri seti:** `http://demo.tigonproject.com/Coffee+Shop+Sales.zip`

## Veri seti

| | |
|---|---|
| Dosya | `Coffee Shop Sales.xlsx` (repoya eklenmedi; yukarıdaki bağlantıdan indirilebilir) |
| Dönem | 1 Ocak – 30 Haziran 2023 (181 gün) |
| Şubeler | Astoria, Hell's Kitchen, Lower Manhattan |
| Boyut | 149.116 satış satırı, 11 sütun; eksik veya tekrar eden kayıt yok |
| Toplam ciro | $698.812 (ciro = adet × birim fiyat) |

## Bulgular

1. **Ciro 6 ayda ikiye katlandı ve büyümeyi müşteri sayısı getirdi.** Aylık ciro $81,7K'dan $166,5K'ya çıktı. Günlük satış satırı 559'dan 1.178'e yükselirken satır başına gelir $4,7'de sabit kaldı. Üç şube de aynı hızda büyüdü (+%102 ile +%105 arası).
2. **Gün sabah kazanılıyor ve sabah büyümeye yetişemiyor.** Cironun %46'sı 07:00–11:00 arasında geliyor; hafta içi ile hafta sonu arasındaki fark yalnızca %1,2. Ocak'tan Haziran'a günlük ciro 08:00–09:59 arasında ×1,98, günün geri kalanında ×2,15 büyüdü. Sabah yükü öğleden sonranın Hell's Kitchen'da 3,6, Lower Manhattan'da 2,7, Astoria'da 2,3 katı.
3. **Satışı üç içecek taşıyor, müşteri başına harcama büyümüyor.** Kahve, çay ve sıcak çikolata cironun %77'si. 80 ürünün 24'ü cironun yarısını getiriyor. Her 100 içeceğe yalnızca 18–22 unlu mamul satılıyor.

## Öneri: Sabah ekibini güçlendirin

1. 07:00–11:00 arasına her şubede +1 kişi; personeli sakin öğleden sonra saatlerinden ve Lower Manhattan'ın neredeyse boş akşamından (18:00 sonrası cironun %3,3'ü) kaydırın.
2. Sabahları ikinci ödeme noktası ve önceden sipariş (QR veya telefon).
3. Hızlı sabah kombosu: içecek + unlu mamul.

**Nasıl denenir:** 4 hafta yalnızca Hell's Kitchen'da uygulanır, diğer iki şube karşılaştırma grubu olur. Sabah saatlik satış ve bekleme süresi ölçülür.

**Beklenen etki:** Sabah, günün geri kalanı kadar büyüseydi ayda yaklaşık $3.400 ek ciro gelirdi. Bu bir üst sınır tahmini.

## Verinin sınırları

- Her `transaction_id` tek bir ürün satırı; aynı fişteki ürünler birleştirilemiyor, gerçek sepet büyüklüğü ölçülemiyor.
- Maliyet, personel ve kira verisi yok; şubelerin kârlılığı karşılaştırılamıyor.
- Veri yalnızca 6 ay; büyümenin ne kadarının mevsimsel olduğu ayrıştırılamıyor.
- Her ayın 1–6. günlerinde sabah satış kaydı yok (Astoria bu günlerde 11:00'den önce hiç satış göstermiyor). Bunun gerçek bir çalışma düzeni mi yoksa kayıt eksiği mi olduğu işletmeyle doğrulanmalı.

## Yöntem

Analiz Claude Code ile, Python (pandas) kullanılarak yapıldı: şube, ay, saat, haftanın günü ve ürün kırılımlarında ciro ve satış adedi hesaplandı; bulgular bu sayılardan çıkarıldı. Sunum Claude'un slayt aracıyla hazırlanıp PDF olarak dışa aktarıldı.

## Kullanılan promptlar

1. Analiz:
   > C. bu verisetini ve ilgili görseldeki istenilenleri karşılayacak şekilde inceler misin? Şıkan bulguları ve önerileri grup arkadaşlarım ile tartışacağım. en az 5 bulgu ve 3 öneride bulunmanı istiyorum. Görevin bir veri analisti olarak incelemeni isityorum
2. Bulguları birleştirme ve öneriyi geliştirme:
   > bu bulgulardan 1.bulgu hariç kalan buguları harmanlayarak 3 bulguda toplan. 3 öneriden En etkili olacak olan öneriyi geliştir ve grafikler içeren kısa bir özet sunum açıkla. Bu sunum işletme sahibine yapılacak olarak düşün. Bakan kişileirn bulguları net bir şekilde anlayabilmesine ve yorumlayabilmesini sağla. Ne yapılması gerektiğini öner.
3. Kısa sunum:
   > Basit 1-2 sayfalık grafik bulunan içerisinde 3 bulgunun ve bir önerinin yer aldığı sunum oluşturur musun?

## Dosyalar

| Dosya | İçerik |
|---|---|
| `Kafe Satışları Kısa Sunum.pdf` | 2 slaytlık sunum: grafikli 3 bulgu ve tek öneri |
| `sunum-kaynak/` | Aynı sunumun kaynak dosyaları (slayt HTML'leri ve stil) |
| `Kafe_Satis_Analizi.pptx` | 12 slaytlık ayrıntılı analiz sunumu: 5 bulgu, 3 öneri, varsayımlar |
| `biz.pptx` | Ekibin hazırladığı sunum |
| `gorsel/gorev-c.jpeg` | Tigon Project'in Görev C slaytı |
