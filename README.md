# Youssef Tatou

I work on embedded control systems, voice interfaces and web development. Here are five public projects with examples you can run or inspect.

## [LineFollowerCar](https://github.com/Infaber/LineFollowerCar) · C++ and ESP32

Nine infrared sensors measure where the line is relative to the car. A [PID controller](https://github.com/Infaber/LineFollowerCar/blob/main/src/PID.cpp) turns that offset into a steering correction. The [motor controller](https://github.com/Infaber/LineFollowerCar/blob/main/src/MotorController.cpp) then adjusts the two wheels independently.

[Run the steering example](https://github.com/Infaber/LineFollowerCar#a-repeatable-steering-check) to see how the motors respond to four simulated sensor readings and a stop command, without connecting an ESP32.

## [Driving Simulator](https://github.com/Infaber/Driving-Simulator) · C++20 and Bullet Physics

How far ahead should a simulated car look when steering into a bend? My [Pure Pursuit controller](https://github.com/Infaber/Driving-Simulator/blob/main/src/game/LineFollowerMode.cpp) varies that distance with speed. [Try the standalone example](https://github.com/Infaber/Driving-Simulator#try-the-steering-calculation) or explore the [simulated lidar and distance sensors](https://github.com/Infaber/Driving-Simulator/blob/main/src/game/sensors/Sensors.cpp).

## [VINA Showcase](https://github.com/Infaber/VINA-Showcase) · Python and home automation

What happens when a lamp stops responding mid-conversation? [Replay the example](https://github.com/Infaber/VINA-Showcase#run-the-demo) or inspect [six tests](https://github.com/Infaber/VINA-Showcase/blob/main/test_demo.py) covering follow-up commands, brightness limits and recovery. The demo runs offline with a simulated lamp.

## [Ariana](https://github.com/Infaber/Assistant) · Python and home automation

Ariana is a macOS voice assistant. Its [recovery tests](https://github.com/Infaber/Assistant/blob/main/ariana/tests/test_recovery.py) explore what happens when a connection drops during a request.

## [U.-KA. festival website](https://github.com/Infaber/ukaa-website) · Volunteer IT work

For the U.-KA. festival website, I [added HTTP security headers and updated the service worker cache](https://github.com/Infaber/ukaa-website/commit/59a78d6051c7931c4671994c5972f3499e05faa3) so returning visitors could get the new headers on previously cached pages.
