
## How fast do our sensors need to be?

To get 650Hz, they mathematically need to take less than 1.5ms to read. Next we account for 200us of KC + 32us of scheduling + 7us of motors + 10us of other stuff. This sums to 249us. **Which means our sensors actually should take less than 1.2ms to read.**

## Choosing Sensors

In order to be able to read our sensors at 650Hz, we can't rely on any packaged sensors. They'll all just too slow to change. So we will use simple diode and phototransistors which are much faster. The biggest factor I think will be angle-of-half-sensitivity/intensity.

IR Emitting Diodes:

| Part Number | Wavelength | Half Angle | Datasheet | Purchasing |
|-------------|------------|------------|-----------|------------|
| VSLY5850 | 850nm | 3 | [datasheet](https://www.vishay.com/docs/83160/vsly5850.pdf) | [digikey](https://www.digikey.com/products/en?keywords=VSLY5850) |
| VSLY5940 | 940nm | 3 | [datasheet](https://www.vishay.com/docs/84240/vsly5940.pdf) | [digikey](https://www.digikey.com/products/en?keywords=VSLY5940) |
| VSMB2943SLX01 | 940nm | 25 | [datasheet](http://www.vishay.com/docs/83479/vsmb2943slx01.pdf) | [digikey](https://www.digikey.com/product-detail/en/vishay-semiconductor-opto-division/VSMB2943SLX01/VSMB2943SLX01CT-ND/3984779) |
| VSMY2853SL | | | | [digikey](https://www.digikey.com/product-detail/en/vishay-semiconductor-opto-division/VSMY2853SL/VSMY2853SLCT-ND/3984776) |
| VSLB3948 | 940nm | +-22 | [datasheet](https://www.mouser.com/ds/2/427/vslb3948-710133.pdf) | [Mouser] | (https://www.mouser.com/ProductDetail/Vishay-Semiconductors/VSLB3948?qs=%2fha2pyFaduivydJfgw4dmQ2UFLv1CjjqA1X4czFmmu8%3d) |
 


IR Phototransistors:

| Part Number | Wavelength | Half Angle | Datasheet | Purchasing |
|-------------|------------|------------|-----------|------------|
| BPW77NB | 850nm | 10 | [datasheet](https://www.vishay.com/docs/81527/bpw77n.pdf) | [digikey](https://www.digikey.com/products/en?keywords=BPW77NB) |
| BPV11F | 940nm | 15 | [datasheet](https://www.vishay.com/docs/81505/bpv11f.pdf) | [digikey](https://www.digikey.com/products/en?x=0&y=0&lang=en&site=us&KeyWords=BPV11F) |
| VEMT2023SLX01 | 860nm | 35 | [datasheet](http://www.vishay.com/docs/84166/vemt2023slx01.pdf) | [digikey](https://www.digikey.com/product-detail/en/vishay-semiconductor-opto-division/VEMT2023SLX01/VEMT2023SLX01CT-ND/4327678) |

The 940nm receivers have a day light filter on them, so I think we should use those even though they have a wider half angle. These are highlighted in bold

## Beam patterns

BPV11F Receiver

![BPV11F](https://i.imgur.com/5e2ITNw.png)

VSLY5940 Emitter

![VSLY5940](https://i.imgur.com/p79cF91.png)

## General Circuit Schematic

![IR Circuit](https://cdn.instructables.com/F5J/0M4Y/HVKOI416/F5J0M4YHVKOI416.LARGE.jpg)
