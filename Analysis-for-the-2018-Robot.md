Our goal is to set up the design criteria to help us pick hardware and justify our design decisions.

**Warning: You need the Github With Mathjax plugin to view these equations properly**
https://chrome.google.com/webstore/detail/github-with-mathjax/ioemnmodlmafdkllaclgeombjnmnbima?hl=en

# Profiling & Other Analysis

## How fast does our control loop need to be?

Control loop means the thing that computes desired wheel velocities, not the actual PID controller.

Let's assume we want to perform a 90 degree turn at 0.6 m/s. The radius of that turn is 0.09m, so the arc length is $\frac{2\pi0.09}{4} = 0.14137m$. This means it will take $\frac{0.14137m}{0.6m/s} = 0.2356s$ to complete a turn. If we want to have 100 control update over the course of this turn, we need our control loop to have a period of 0.002356s, which is 425Hz.

The current control loop speed is 100Hz (0.01s) and our current ArcTurn speed is $0.75 * 0.6 = 0.5 m/s$. At that speed it takes $\frac{0.14137m}{0.5cm/s} = 0.28274s$ to complete the turn. This means we are getting $\frac{0.28274s}{0.01s} = 28.27$ updates during the turn! That's not as bad as I thought...

If we ran at 1kHz and we want 100 updates, then we our turn time could be as short as 0.1 seconds, which means $\frac{0.14137m}{0.1s} = 1.4137m/s$ is our maximum speed.

### Our Goal

Last year we drove at 60 cm/s, and we want to up that to 90 cm/s. We also want 100 updates during a 90 degree turn. 100 updates means our 90 degree arc would be 100 straight line segments, that's pretty accurate! Professor Onal also agreed that number is good enough. At 0.9 m/s, the turn would take $\frac{0.14137m}{0.9m/s} = 0.15707s$. Our control loop period must therefore be 0.0015707s, which is 636.6Hz. For sanity, let's round that up to 650Hz.

*Our target control loop rate is 650Hz*.

This doesn't necessarily answer the question of how fast our PID controller should be. We need to experiment to see if faster PID control loop rate gives better response time and steady state error.

### Profiling results

|Key      | Average time (micros)|
|---------|----------------------|
|Schedule | 31.571               |
|Sensors  | 79.741               |
|KC       | 186.953              |
|Motors   |  7.012               |

**Total Time: †305.277 us**

This means we could run at $\frac{1,000,000}{305.277} = 3275.7Hz$, or 3.275kHz?!?! But we're only running at 100Hz. Our code is waiting/blocking and could be running way faster.

†This is just the some of these measured times, which does not include a small amount of other code. There could be another ~10us of total loop time.


## how high resolution do our encoders need to be?

Let's set our constraints. We want to estimate our wheel velocity every 1.5ms (which we do because 650Hz). We want to be able to measure between 0.2m/s and 1m/s (0.2 is the will then be the slowest we are able to go), with less than 5% error.

If we read the encoder every 1.5ms, and we are traveling 0.2m/s, given wheel radius of 0.0145m, then our rotational speed is $\frac{0.2m}{1s} \frac{1}{2\pi0.0145m} = 2.195$ rotations per second. If we want to measure this 650 times a second, that's $\frac{2.195rot}{1s} \frac{1s}{650cycle}=0.00337rot/cycle$. Here a cycle refers to a control loop update. If we have a 10 bit resolution encoder, then we have $\frac{0.00337rot}{1cycle} \frac{2^{10}counts}{1rot} = 3counts/cycle$. This is not enough, because being off by one count would mean 33% error in velocity estimate. Essentially, we want 20counts/cycle so that we have 5% error. Of course this error is less problematic at higher speeds (more counts). But to acheive 5% error at 20m/s we need $0.00337*2^n=20$, so n=12.535, which rounds up to 13. We can then see what happens at 1m/s. At 1m/s we go $\frac{1}{1}\frac{1}{2\pi0.0145}=10.976rot/s$, then $10.976rot/s \frac{1s}{650cycle} = 0.0169rot/cycle$, then $0.0169rot/cycle \frac{2^{13}count}{1rotation}=138.33count/cycle$ which is a bit more than we need.

**So, we need a 13 bit encoder on the output shaft if we want to be able to measure speeds within 0.2 and 1m/s at 650Hz with at most 5% error.**

Lets consider what would happen if we put it on the input shaft. We have a gear ratio of 50:1 (the input shaft spins 50 times faster than the output shaft). Solve the following for n: $\frac{0.00337rot \text{(output)}}{1cycle} \frac{50 rot \text{(input)}}{1rot \text{(output)}} \frac{n counts}{1rot} = 20counts/cycle$. If you solve this, n=119.

** This means we would need an encoder with 119 CPR or more on the input shaft**

Lets figure out how many interrupts will happen per second at 1m/s. $\frac{119counts}{1rot} \frac{10.9762rot}{1s} = 1.306kHz$ (interrupts per second).

### Evaluating The AS5048A as our Encoder

The AS5048A is a 14bit magnetic rotation position sensor. You mount the board a few millimeters from a 5mm dimaeter magnet, and you can read the position via SPI. We must first consider the error on the sensor, which according to the datasheet is 2.73LSB rms. Therefore, the number of ticks it can be off by at any given position is $2^{\sqrt{2.73}} = 3.14$ ticks. Out of a total $2^{14}=16384$ ticks, this error of 3.14 ticks is "negligible".

## Profiling encoder counts

In order to decide whether we should do our encoder counting on the teensy or another chip, we need to count how much CPU encoder counting eats up. We do this by comparing the amount of time a blocking piece of code takes when motors are moving versus stationary. When the motor is stationary, the encoders will not generate any interrupts. When they are moving, the encoder will generate lots of interrupts and the same for loop will take up more time.

Run the `profile_encoders` program in `real/main` to generate these numbers:

microseconds per count = 0.575us

So, if we want use 14 bit output-shaft encoders at 0.9m/s how long per control loop will it take to count encoders?

$$0.9m/s \frac{1rot}{2\pi0.0145m} \frac{1s}{650cycle} \frac{2^14count}{1rot} \frac{0.575us}{1count} = 0.107us per cycle$$

In other words, it will take 100 *nanoseconds* per control loop to count our encoders at 90cm/s with 119 CPR encoders on the input shaft.

[here's the dimensional analysis in a more readable form](https://latex.codecogs.com/gif.latex?\LARGE&space;\frac{0.9m}{1s}&space;*&space;\frac{1\text{&space;outer&space;shaft&space;rotation}}{2\pi*0.0145m}&space;*&space;\frac{1s}{650\text{&space;cycle}}&space;*&space;\frac{50\text{&space;inner&space;shaft&space;rotation}}{1\text{&space;outer&space;shaft&space;rotation}}&space;*&space;\frac{119\text{&space;counts}}{1\text{&space;inner&space;shaft&space;rotation}}&space;*&space;\frac{0.575us}{1\text{&space;count}}&space;=&space;\frac{0.107us}{\text{cycle}})

In other words, yes we can count encoder interrupts on the teensy and it won't matter at all.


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

