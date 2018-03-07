Control loop means the thing that computes desired wheel velocities, not the actual PID controller.

Let's assume we want to perform a 90 degree turn at 0.6 m/s. The radius of that turn is 0.09m, so the arc length is $\frac{2\pi0.09}{4} = 0.14137m$. This means it will take $\frac{0.14137m}{0.6m/s} = 0.2356s$ to complete a turn. If we want to have 100 control update over the course of this turn, we need our control loop to have a period of 0.002356s, which is 425Hz.

The current control loop speed is 100Hz (0.01s) and our current ArcTurn speed is $0.75 * 0.6 = 0.5 m/s$. At that speed it takes $\frac{0.14137m}{0.5cm/s} = 0.28274s$ to complete the turn. This means we are getting $\frac{0.28274s}{0.01s} = 28.27$ updates during the turn! That's not as bad as I thought...

If we ran at 1kHz and we want 100 updates, then we our turn time could be as short as 0.1 seconds, which means $\frac{0.14137m}{0.1s} = 1.4137m/s$ is our maximum speed.

### Our Goal

Last year we drove at 60 cm/s, and we want to up that to 90 cm/s. We also want 100 updates during a 90 degree turn. 100 updates means our 90 degree arc would be 100 straight line segments, that's pretty accurate! Professor Onal also agreed that number is good enough. At 0.9 m/s, the turn would take $\frac{0.14137m}{0.9m/s} = 0.15707s$. Our control loop period must therefore be 0.0015707s, which is 636.6Hz. For sanity, let's round that up to 650Hz.

*Our target control loop rate is 650Hz*.

This doesn't necessarily answer the question of how fast our PID controller should be. We need to experiment to see if faster PID control loop rate gives better response time and steady state error.

## How fast do our sensors need to be?

To get 650Hz, they mathematically need to take less than 1.5ms to read. Next we account for 200us of KC + 32us of scheduling + 7us of motors + 10us of other stuff. This sums to 249us. **Which means our sensors actually should take less than 1.2ms to read.**

## Choosing Sensors

In order to be able to read our sensors at 650Hz, we can't rely on any packaged sensors. They'll all just too slow to change. So we will use simple diode and phototransistors which are much faster. The biggest factor I think will be angle-of-half-sensitivity/intensity.

IR Emitting Diodes:

| Part Number | Wavelength | Half Angle | Datasheet |
|-------------|------------|------------|-----------|
| VSLY5850 | 850nm | 3 | https://www.vishay.com/docs/83160/vsly5850.pdf |
| VSLY5940 | 940nm | 3 | https://www.vishay.com/docs/84240/vsly5940.pdf |

IR Phototransistors:

| Part Number | Wavelength | Half Angle | Datasheet |
|-------------|------------|------------|-----------|
| BPW77NB | 850nm | 10 | https://www.vishay.com/docs/81527/bpw77n.pdf |
| BPV11F | 940nm | 15 | https://www.vishay.com/docs/81505/bpv11f.pdf |

The 940nm receivers have a day light filter on them, so I think we should use those even though they have a wider half angle.

## Other requirements we haven't figured out

 - how many rangefinders do we need
 - what is the worst case accuracy we can tolerate. How accurate do our range finders need to be.

