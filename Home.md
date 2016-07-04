# Welcome to the piezoOsc wiki!

## Piezosensor

Piezosensors make use of the piezoeletric effect, which translates physical changes to the piezo crystal into electrical fields. This effect can be inverted by applying electrical fields to the crystal they vibrate and can produce sound. This how piezosensors are used as buzzers. Anyway here we focus on the inverse effect. By applying force to the sensor we measure changes in its voltage drop.

The basic idea was to use the piezosensors features to craft a simple drum-pad. However the measured values turned out to be really noisy and unpredictable. Additionally we wanted to be as responsive as possible in the constraints of our resources, so filtering the signal over multiple iterations (buffers) was not an option.

## Setup

To work with the piezosensor we used an Arduino for communication and peak-detection and a potentiometer as a parallel resistance, which enables us to easily calibrate the sensitivity of the sensor. After a positive peak was detected the arduino packs a trigger message into a open sound control package (OSC) and sends it to a server on a computer with a pure data (PD) patch. The PD patch plays a drum-kit sample after successfully reading the message. Contained in the message we send the sample volume as additional information which is calculated from the hit intensity.

## Code

Where the magic happens. Given our limitations it was not easy to implement a clean peak-detection an a arduino. A simple local maxima detection was our naive first approach. Turned out that the noise and the post-pulse oscillation contained also maxima which triggered multiple bangs on our sound-system. To avoid this false positive peak detections we calculated the envelope signal of the measured values and finally triggered the event on a local maxima of the calculated envelope.
For the PD patch we created a patch which waits for OSC messages on a serial port. Additionally the patch is able to load 5 samples which are mapped to 5 drum-pads connected to our arduino. Each drum-pad identifies itself with an id attached to the OSC package. This setup enables us to play on 5 drum-pads at the same time, enabling us to test different implementations of the piezosensor. We tested the piezosensor by plugging it into an alu-box, a metal-cap, a plastic-cap, plexiglass and a plastic-box.  
