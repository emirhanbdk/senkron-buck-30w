# 30 W Senkron Buck DC-DC Çevirici

English: 30 W synchronous buck converter (21 V to 15 V / 2 A) with an IR2110 half-bridge
driver, two IRF3205 MOSFETs and STM32F103 complementary PWM at 62.5 kHz with about 150 ns
dead time. Double-layer PCB designed in KiCad and made at home. Documentation is in Turkish.

21 V girişten 15 V / 2 A çıkış veren senkron buck çevirici. Teorik hesaplar, parça
seçimi, LTspice simülasyonları, KiCad'de PCB tasarımı, bobin sarımı ve kartın üretimi
tarafımdan gerçekleştirilmiştir.

![Bitmiş kart](docs/images/uretim/final_ust.jpg)

## Teknik özellikler

| Parametre | Değer |
| :--- | :--- |
| Giriş gerilimi | 21 V DC |
| Çıkış | 15 V / 2 A (30 W) |
| Anahtarlama frekansı | 62,5 kHz |
| Görev oranı | ≈ 0,71 |
| Ölü zaman | ≈ 150 ns (TIM1 DTG = 11 × 13,9 ns, 72 MHz) |
| Güç katı | 2 × IRF3205, IR2110 yarım köprü sürücü (bootstrap) |
| Kontrol | STM32F103 (Blue Pill), TIM1 tamamlayıcı PWM |
| Ana bobin | 120 µH, T106-26 toroid, 36 sarım, 0,8 mm tel |
| Verim | Hesap: %97,2 · LTspice (tam yük): %93,65 |

## Tasarım adımları

Devreyi tek seferde kurmak yerine dört adımda geliştirdim ve her adımı LTspice'ta
kontrol ettim.

1. Temel buck katı: Güç katının tek başına 15 V çıkış verdiğini doğruladım.
2. Giriş kondansatörü: Cin değerini giriş dalgalanma akımına göre hesapladım.
3. EMI filtresi: Girişe π filtre (C, L, C) ekledim.
4. Ölü zaman: İki MOSFET'in aynı anda iletime girmemesi için STM32 TIM1'in ölü zaman
   üretecini kullandım (DTG = 11, yaklaşık 150 ns). Simülasyonda kapı sinyallerini ideal
   darbe kaynaklarıyla verdiğim için dalga şekillerindeki boşluk bu değerden kısa görünüyor.

<p>
<img src="docs/images/simulasyon/asama4_sw_voltage.png" width="49%">
<img src="docs/images/simulasyon/asama4_induktor_akimi.png" width="49%">
</p>

Her adımın şeması ve dalga şekilleri `docs/images/simulasyon/` klasöründe.

## PCB ve üretim

Kartı KiCad'de çift katman çizdim. Güç yolları üst katmanda 1–1,5 mm, sinyal izleri
0,5 mm. Alt katmanı GND düzlemi olarak bıraktım. PCB siparişinin teslim süresini
beklememek için kartı çift taraflı toner transfer yöntemiyle kendim ürettim. Katmanları
hizalama delikleriyle eşledim, via bağlantılarını elle tamamladım.

<p>
<img src="docs/images/kicad/3d_ust.png" width="32%">
<img src="docs/images/uretim/pcb_yapim_ust.jpg" width="32%">
<img src="docs/images/uretim/lehimleme.jpg" width="32%">
</p>

## Tedarikte değişen parçalar

| Parça | Planlanan | Kullanılan | Neden |
| :--- | :--- | :--- | :--- |
| 22 µF kondansatörler | 50 V seramik (THT) | 22 µF 100 V polyester film | THT seramik bulunamadı. Film kondansatör polarize değil ve gerilim payı yüksek |
| TVS diyot (D1) | SMBJ24A | 1.5KE27A | Çalışma gerilimi 23,1 V (21 V girişin üstünde), kenetleme 37,5 V (MOSFET'in 55 V sınırının altında) |

Parça listesinin tamamı: [docs/BOM.md](docs/BOM.md)

## Klasörler

```
hardware/            KiCad 8 projesi (şema, PCB, AMS1117 footprint kütüphanesi)
gerber/v1_prototip/  İlk prototipin gerber ve delik dosyaları
docs/images/         Simülasyon, KiCad ve üretim görselleri
docs/BOM.md          Parça listesi
```

Tasarımı incelemek için `hardware/SenkronBuck_30W.kicad_pro` dosyasını KiCad 8 ile açabilirsiniz.

## Eksikler ve sonraki adımlar

- Verim değeri simülasyon sonucu. Kart üzerindeki yük testi ölçümlerini henüz eklemedim.
- STM32 PWM yazılımını henüz paylaşmadım.
- Anahtarlama düğümünde RC snubber yok. Kartta ölçeceğim salınıma göre sonraki
  revizyonda eklemeyi düşünüyorum.
- `gerber/v1_prototip` ilk prototipe ait ve D1 için DO-15 footprint içeriyor. Son kartı
  `hardware/` altındaki PCB dosyasından ürettim; orada D1'i kullandığım 1.5KE27A'nın
  DO-201AD paketine göre düzelttim.

## Lisans

MIT, bkz. [LICENSE](LICENSE).
