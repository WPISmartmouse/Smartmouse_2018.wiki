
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
| VSLB3940 | 940nm | +-22 | [datasheet](https://www.mouser.com/ds/2/427/vslb3940-247523.pdf) | [Mouser](https://www.mouser.com/ProductDetail/Vishay-Semiconductors/VSLB3940?qs=sGAEpiMZZMvaelWNQAznkWcF%252b%2fuav1%2fR) |
| TSAL6100 | 940 | +-10 | [datasheet](https://www.mouser.com/ds/2/427/tsal6100-279822.pdf) | [Mouser](https://www.mouser.com/ProductDetail/Vishay-Semiconductors/TSAL6100?qs=%2fha2pyFaduj%2fJL3tKoykt1DmG6InivWu%252bespx9W6Bw4%3d) | 
| TSAL6200 | 940 | +-17 | [datasheet](https://www.mouser.com/ds/2/427/tsal6200-240309.pdf) | [Mouser](https://www.mouser.com/ProductDetail/Vishay-Semiconductors/TSAL6200?qs=%2fha2pyFadugu6t6i%2fRKELTA6WpHdxc5orVgzBREejic%3d) |
| TSUS5402 | 950 | +-22 | [datasheet](https://www.mouser.com/ds/2/427/tsus5400-777297.pdf) | [Mouser](https://www.mouser.com/ProductDetail/Vishay-Semiconductors/TSUS5402?qs=%2fha2pyFadujbTwHCd%2foGs%2fJT0%2fkjPLAsF1ELJPeYheg%3d)|
 


IR Phototransistors:

| Part Number | Wavelength | Half Angle | Datasheet | Purchasing |
|-------------|------------|------------|-----------|------------|
| BPW77NB | 850nm | 10 | [datasheet](https://www.vishay.com/docs/81527/bpw77n.pdf) | [digikey](https://www.digikey.com/products/en?keywords=BPW77NB) |
| BPV11F | 940nm | 15 | [datasheet](https://www.vishay.com/docs/81505/bpv11f.pdf) | [digikey](https://www.digikey.com/products/en?x=0&y=0&lang=en&site=us&KeyWords=BPV11F) |
| VEMT2023SLX01 | 860nm | 35 | [datasheet](http://www.vishay.com/docs/84166/vemt2023slx01.pdf) | [digikey](https://www.digikey.com/product-detail/en/vishay-semiconductor-opto-division/VEMT2023SLX01/VEMT2023SLX01CT-ND/4327678) |
| TEFT4300 (3mm) | 940nm | +-30 | [datasheet](http://www.vishay.com/docs/81549/teft4300.pdf) | |
| LTR-209 (3mm) | 940nm | +-8 | [datasheet](https://www.mouser.com/ds/2/239/LTR-2091-1175506.pdf) | [Mouser](https://www.mouser.com/ProductDetail/Lite-On/LTR-209?qs=%2fha2pyFadui4X6Gikg5n2jTNwIpnSZ2hJE%2fy3UCMKko%3d) | 
| LTR-4206E | 940nm | +-10 | [datasheet](http://optoelectronics.liteon.com/upload/download/DS-50-92-0073/R4206E.pdf) | [digikey](https://www.digikey.com/product-detail/en/lite-on-inc/LTR-4206E/160-1030-ND/121710) |
| TEKT5400S | 940nm | +-37 | [datasheet](http://www.vishay.com/docs/81569/tekt5400.pdf) | [digikey](https://www.digikey.com/product-detail/en/vishay-semiconductor-opto-division/TEKT5400S/TEKT5400S-ND/1681176) |


The 940nm receivers have a day light filter on them, so I think we should use those even though they have a wider half angle. These are highlighted in bold

## Beam patterns

BPV11F Receiver

![BPV11F](https://i.imgur.com/5e2ITNw.png)

VSLY5940 Emitter

![VSLY5940](https://i.imgur.com/p79cF91.png)

## General Circuit Schematic

![IR Circuit](https://cdn.instructables.com/F5J/0M4Y/HVKOI416/F5J0M4YHVKOI416.LARGE.jpg)


### Choosing the resistor value

For the phototransistor side, there is a resistor (R1 on the 2018 sensor board) which adjusts the sensitivity. 

[This source](http://www.onsemi.com/pub/Collateral/AN-3005-D.PDF) offers this equation:

$$ V_{cc} > R_1 * I_{cc} $$

The datasheet for the LTR-209 lists the "On State Collector Current" as 4ma typical--which I think means the $I_{cc}$ from above. our $V_{cc}$ should be 3.3v. So that means $R_1$ should be less than $\frac{3.3}{0.004}=825\Omega$. The lower R1 is, the higher sensitivity will be. We picked $360\Omega$ for our testing.

### Testing with $360\Omega$ R1

We built two sensors and mounted them to a 3d printed part which positions them a repeatable and known distance to a flat surface.

|Sensor Board Letter|Mean ADC Value over 50 samples|
|-------------------|---------|
|A|116.56|
|B|351.72|