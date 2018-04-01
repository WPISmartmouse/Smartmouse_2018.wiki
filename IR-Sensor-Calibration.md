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


I took readings every 5 mm with a jig and fit a power model $a*x^b+c$ to the data. These are the results averaging ten samples per distance, and a few different trials. You can reproduce these results with this command:

    cd docs/ir_sensor_testing
    cat no_outliers.txt | xargs ./compute_calibration_parameters.py --logs

|sensor|a|b|
|------|-|-|
|D|179.709710|0.000190|
|A|179.682757|0.000215|
|B|179.576891|0.000309|
|E|179.562822|0.000313|
|G|179.632758|0.000246|
|H|179.633687|0.000254|
|F|179.682719|0.000210|

Based on the extensive testing I did in different lighting conditions, we _do_ need to model each sensor separately. If we do this, and we can model the reflectivity of the material we can expect ~5mm accuracy from each sensor