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

1. **Üç şube başa baş gidiyor ve hepsi altı ayda günlük cirosunu ikiye katladı.** Altı aylık cirolar Hell's Kitchen'da $236,5K, Astoria'da $232,2K, Lower Manhattan'da $230,1K. Büyüme müşteriden geliyor: günlük sipariş 438'den 924'e çıktı, ortalama sipariş 6 ay boyunca yaklaşık $6'da kaldı.
2. **Gün sabah kazanılıyor.** Cironun %46'sı 07:00–11:00 arasında geliyor. Hell's Kitchen'da sabah saatleri öğleden sonranın 3,5 katı yoğun, Astoria gün boyu daha dengeli.
3. **Çoğunlukla içecek satılıyor ve müşterilerin dörtte üçü yanına bir şey almıyor.** Kahve, çay ve sıcak çikolata cironun %77'si. Siparişlerin %75'i tek ürün, yalnızca %19'unda fırın ürünü var. Fırın ürünü olan sipariş ortalama $8,78, olmayan $5,32.

## Öneri: Her içeceğin yanına bir fırın ürünü

1. Kasada tek soru: “Yanına kruvasan ister misiniz?” Lower Manhattan ekibinin alışkanlığını diğer şubelere öğretin.
2. İçecek + fırın ürünü kombo menüsü; menü panosunda ve kasada görünür olsun.

**Nasıl denenir:** Önce 4 hafta Hell's Kitchen'da uygulanır, sonuca göre üç şubeye yayılır. Her hafta fırın ürünü eklenme oranı, ortalama sipariş ve öğleden sonra cirosu ölçülür.

**Beklenen etki:** Diğer şubeler Lower Manhattan seviyesine (%21,6) çıkarsa 6 ayda yaklaşık $10.000, üç şube de %25'e çıkarsa yaklaşık $24.000 ek ciro. Kaba bir tahmindir.

Sabah saatlerine iş gücü desteği ve öğleden sonra satışlarını artırma önerilerini de değerlendirdik, ikinci planda bıraktık.

## Verinin sınırları

- Dosyada fiş numarası yok, her `transaction_id` tek bir ürün satırı. Aynı şubede aynı saniyede girilen satırları tek sipariş saydık; sipariş sayıları ve oranları bu yüzden tahmindir.
- Maliyet, personel ve kira verisi yok; şubelerin kârlılığı karşılaştırılamıyor.
- Veri yalnızca 6 ay; büyümenin ne kadarının mevsimsel olduğu ayrıştırılamıyor.
- Her ayın 1–6. günlerinde sabah satış kaydı yok (Astoria bu günlerde 11:00'den önce hiç satış göstermiyor). Bunun gerçek bir çalışma düzeni mi yoksa kayıt eksiği mi olduğu işletmeyle doğrulanmalı.

## Yöntem

Analiz Claude Code ile, Python (pandas) kullanılarak yapıldı: şube, ay, saat, haftanın günü ve ürün kırılımlarında ciro ve satış adedi hesaplandı; bulgular bu sayılardan çıkarıldı. Sunum Claude'un slayt aracıyla hazırlanıp PDF olarak dışa aktarıldı.



## Dosyalar

| Dosya | İçerik |
|---|---|
| `Kafe Satışları Kısa Sunum.pdf` | 2 slaytlık kısa sunum: grafikli 3 bulgu ve sabah saatleri için öneri |
| `sunum-kaynak/` | Aynı sunumun kaynak dosyaları (slayt HTML'leri ve stil) |
| `Kafe_Satis_Analizi.pptx` | 12 slaytlık ayrıntılı analiz sunumu: 5 bulgu, 3 öneri, varsayımlar |
| `biz.pptx` | Ekibin son sunumu: 3 bulgu ve fırın ürünü önerisi |
| `gorsel/gorev-c.jpeg` | Tigon Project'in Görev C slaytı |
