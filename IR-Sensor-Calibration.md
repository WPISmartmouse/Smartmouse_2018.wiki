Since we are now just using diodes and phototransistors, we need to think to calibrate them. The ADC readings we get will not equal to the distance in meters, and in fact they are not even linearly related. Furthermore, each sensor is different because of the angle and mounting location.

|Sensor Letter|Location|
|-------------|--------|
|A|front left|
|B|back left|
|C|not on the robot|
|D|front right|
|E|front|
|F|Gerald left|
|G|Gerald right|
|H|back right|
|I|no on the robot|


I took readings every 5 mm with a jig and fit a power model $a*x^b+c$ to the data. These are the results.

|sensor|a|b|c|
|-|-|-|-|
|B|-156.679419|0.000347|157.095853|
|A|-155.561584|0.000248|155.877351|
|F|-189.857415|0.000201|190.178825|
|E|-171.331527|0.000333|171.775895|
|G|-197.062215|0.000213|197.406133|
|D|-201.137667|0.000176|201.437142|
|H|-205.447401|0.000193|205.797144|
