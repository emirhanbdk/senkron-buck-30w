<!-- English summary -->
> **30 W synchronous buck converter (21 V → 15 V / 2 A).** IR2110 half-bridge driver,
> two IRF3205 MOSFETs and an STM32F103 generating complementary PWM at 62.5 kHz with
> 150 ns dead-time. Designed in KiCad 8 as a double-layer board and fabricated in-house.
> LTspice simulation shows 93.65% efficiency at full load. *Documentation below is in Turkish.*

---

# 30 W Senkron Buck DC-DC Çevirici

Bu proje, 21 V DC girişten 15 V / 2 A çıkış sağlayan bir senkron alçaltıcı çeviricinin
tasarım ve üretim çalışmasını içerir. Teorik hesaplar, komponent seçimi, LTspice
simülasyonu, KiCad PCB tasarımı, endüktör sarımı ve kartın üretimi tarafımdan
gerçekleştirilmiştir.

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
| Ana endüktör | 120 µH, T106-26 toroid, 36 sarım, 0,8 mm tel |
| Verim | Hesap: %97,2 · LTspice (tam yük): %93,65 |

## Tasarım yaklaşımı

Devre tek adımda kurulmak yerine dört aşamada geliştirilmiş, her aşama LTspice ile
doğrulanmıştır:

1. **Temel buck katı:** Güç katının tek başına 15 V çıkışa oturduğu doğrulandı.
2. **Giriş kondansatörü:** Cin değeri giriş dalgalanma akımı hesabıyla belirlendi.
3. **EMI önlemleri:** Girişe π filtre (C – L – C) eklendi.
4. **Ölü zaman ayarı:** İki MOSFET'in eş zamanlı iletimini önlemek için STM32 TIM1'in
   donanım ölü zaman üreteci kullanıldı (DTG = 11, yaklaşık 150 ns). Anahtarlama geçişi ve
   endüktör akımı LTspice'ta incelendi. Simülasyonda kapı sinyalleri ideal darbe
   kaynaklarıyla modellendiği için dalga şekillerindeki boşluk, kenar süreleri nedeniyle
   bu değerden kısa görünür.

<p>
<img src="docs/images/simulasyon/asama4_sw_voltage.png" width="49%">
<img src="docs/images/simulasyon/asama4_induktor_akimi.png" width="49%">
</p>

Her aşamaya ait şema ve dalga şekilleri `docs/images/simulasyon/` klasöründedir.

## PCB tasarımı ve üretim

Kart KiCad'de çift katman olarak tasarlandı. Güç yolları üst katmanda 1–1,5 mm, sinyal
izleri 0,5 mm genişliktedir; alt katman GND düzlemi olarak kullanıldı. Teslim süresi
nedeniyle harici PCB siparişi yerine kart, çift taraflı toner transfer yöntemiyle elde
üretildi; katmanlar hizalama delikleriyle eşlendi, via bağlantıları elle tamamlandı.

<p>
<img src="docs/images/kicad/3d_ust.png" width="32%">
<img src="docs/images/uretim/pcb_yapim_ust.jpg" width="32%">
<img src="docs/images/uretim/lehimleme.jpg" width="32%">
</p>

## Tedarik sürecinde yapılan değişiklikler

| Kalem | Planlanan | Kullanılan | Gerekçe |
| :--- | :--- | :--- | :--- |
| 22 µF kondansatörler | 50 V seramik (THT) | 22 µF 100 V polyester film | THT seramik temin edilemedi; film tip polarize değildir ve gerilim payı yüksektir |
| TVS diyot (D1) | SMBJ24A | 1.5KE27A | Çalışma gerilimi 23,1 V (> 21 V giriş), kenetleme 37,5 V (< 55 V MOSFET sınırı) |

Kullanılan parçaların tam listesi: [docs/BOM.md](docs/BOM.md)

## Depo yapısı

```
hardware/            KiCad 8 projesi (şema, PCB, AMS1117 footprint kütüphanesi)
gerber/v1_prototip/  İlk prototip için üretilen gerber ve delik dosyaları
docs/images/         Simülasyon, KiCad ve üretim görselleri
docs/BOM.md          Parça listesi
```

Proje, `hardware/SenkronBuck_30W.kicad_pro` dosyası KiCad 8 ile açılarak incelenebilir.

## Sınırlamalar ve sonraki adımlar

- Belirtilen verim değeri simülasyon sonucudur; kart üzerindeki yük testi ölçümleri bu
  depoya henüz eklenmemiştir.
- STM32 PWM yazılımı bu depoda yer almamaktadır.
- Anahtarlama düğümünde RC snubber bulunmamaktadır. Kart üzerinde ölçülecek salınıma
  göre bir sonraki revizyonda eklenmesi değerlendirilecektir.
- `gerber/v1_prototip` ilk prototipe aittir ve D1 için DO-15 footprint içerir.
  Nihai kart `hardware/` altındaki PCB dosyasından üretilmiştir; bu dosyada D1,
  kullanılan 1.5KE27A'nın DO-201AD paketine göre düzeltilmiştir.

## Lisans

MIT — bkz. [LICENSE](LICENSE).
