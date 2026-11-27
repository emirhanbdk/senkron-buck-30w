# Parça listesi

Kart üzerinde kullanılan parçalar. Tedarik sürecinde değişen kalemler nihai hâlleriyle listelenmiştir.

| Ref | Parça | Not |
| :--- | :--- | :--- |
| Q1, Q2 | IRF3205, TO-220 | Üst ve alt taraf MOSFET, ayrı soğutucularla |
| U1 | IR2110, DIP-14 | Yarım köprü sürücü, soketli |
| U2 | L7812CV | 21 V → 12 V (IR2110 beslemesi) |
| U3 | AMS1117-3.3 modülü | 12 V → 3,3 V (STM32 ve IR2110 lojik tarafı) |
| J3, J4 | STM32F103C8T6 Blue Pill | PWM ve ölü zaman üretimi |
| L1 | 120 µH, T106-26 toroid | 36 sarım, 0,8 mm emaye tel (elle sarıldı) |
| Lf | 22 µH, T106-26 toroid | 16 sarım, giriş EMI filtresi |
| C1, C2, C3, C_EMI | 22 µF 100 V polyester film | Giriş, çıkış ve filtre kondansatörleri |
| C4 | 100 µF 50 V elektrolitik | Giriş bulk |
| Cout_bulk | 100 µF 25 V elektrolitik | Çıkış bulk |
| C8 | 100 µF elektrolitik | 12 V hattı bulk |
| C9 | 10 µF | 12 V hattı |
| C10 | 10 µF | 3,3 V hattı |
| C5 | 100 nF seramik | 12 V hattı dekuplaj |
| C6 | 100 nF seramik | 3,3 V hattı dekuplaj |
| C7 | 100 nF seramik | Giriş (Vin) dekuplaj |
| Cboot | 1 µF 50 V seramik | Bootstrap |
| D2 | UF4007 | Bootstrap diyodu |
| Rg_HS, Rg_LS | 10 Ω 1/4 W | Gate seri direnci |
| Rgs_HS, Rgs_LS | 10 kΩ 1/4 W | Gate-source çekme direnci |
| Z1, Z2 | BZX85C15 | Gate-source koruma (15 V) |
| D1 | 1.5KE27A | Giriş aşırı gerilim koruması (TVS) |
| F1 | 3 A gecikmeli cam sigorta, 5×20 mm | Yuvalı |
| J1, J2 | 2 pinli vidalı klemens, 5,08 mm | Giriş ve çıkış |
| — | 7,5 Ω 50 W ve 15 Ω 25 W alüminyum gövdeli direnç | Tam yük ve yarı yük test yükü |
