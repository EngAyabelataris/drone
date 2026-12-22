# Drone-Control

A four-motor ESP32 drone, put together, wired and programmed by Aya Abdelkader Belataris, with an iPad remote over Wi-Fi. This page lets you try the remote in 3D.

**Live site:** https://engayabelataris.github.io/drone/

## How it works
- The ESP32 creates its own Wi-Fi network and serves the control page
- The iPad opens the page in Safari: a slider from 0 to 160, three preset speeds and a STOP button
- Failsafe: after 2.5 seconds without a signal, the motors stop

## Hardware
- ESP32 DevKit V1, 1 kHz 8-bit PWM
- 2 x DRV8833 motor drivers, 4 coreless motors
- MPU-6050 tilt sensor (wired, feedback loop not closed yet)
- LiPo battery

## Measured on the bench
- 91 g total mass, 1.4 A at duty 155, battery voltage from 4.1 V down to 3.8 V
- It lifts a little but is still too heavy to fly freely

## Next
A lighter frame, tilt feedback for balance, and left and right steering.

3D rendering uses [three.js](https://threejs.org) (MIT).
