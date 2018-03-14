
## How fast do our sensors need to be?

To get 650Hz, they mathematically need to take less than 1.5ms to read. Next we account for 200us of KC + 32us of scheduling + 7us of motors + 10us of other stuff. This sums to 249us. **Which means our sensors actually should take less than 1.2ms to read.**

## Choosing Sensors

In order to be able to read our sensors at 650Hz, we can't rely on any packaged sensors. They'll all just too slow to change. So we will use simple diode and phototransistors which are much faster. The biggest factor I think will be angle-of-half-sensitivity/intensity.

IR Emitting Diodes:

| Part Number | Wavelength | Half Angle | Datasheet |
|-------------|------------|------------|-----------|
| VSLY5850 | 850nm | 3 | https://www.vishay.com/docs/83160/vsly5850.pdf |
| VSLY5940 | 940nm | 3 | https://www.vishay.com/docs/84240/vsly5940.pdf |
| **VSMY2853SL** | 850nm | 28 | http://www.vishay.com/docs/83481/vsmy2853sl.pdf |


IR Phototransistors:

| Part Number | Wavelength | Half Angle | Datasheet |
|-------------|------------|------------|-----------|
| BPW77NB | 850nm | 10 | https://www.vishay.com/docs/81527/bpw77n.pdf |
| BPV11F | 940nm | 15 | https://www.vishay.com/docs/81505/bpv11f.pdf |
| **VEMT2023SLX01** | 860nm | 35 | https://www.vishay.com/docs/81527/bpw77n.pdf |



The 940nm receivers have a day light filter on them, so I think we should use those even though they have a wider half angle.