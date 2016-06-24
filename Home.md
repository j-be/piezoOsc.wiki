# Welcome to the piezoOsc wiki!

## Piezosensor

Piezosensors make use of the piezoeletric effect, which translates physical changes to the piezo crystal into electrical fields. This effect can be inverted by applying electrical fields to the crystal they vibrate and can produce sound. This how piezosensors are used as buzzers. Anyway here we focus on the inverse effect. By applying force to the sensor we measure changes in its voltage drop.

The basic idea was to use the piezosensors features to craft a simple drum-pad. However the measured values turned out to be really noisy and unpredictable. Additionally we wanted to be as responsive as possible in the constraints of our resources, so filtering the signal over multiple iterations (buffers) was not an option.

## Setup

To work with the piezosensor we used an Arduino for communication and peak-detection and a potentiometer as a parallel resistance, which enables us to easily calibrate the sensitivity of the sensor.



## Code

