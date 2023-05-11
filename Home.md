# Devan Metz DIY Mid Drive EBike
I will be updating this repository with design files and updates for my DIY EBike

![](https://github.com/DevanMetz/DIY-Mid-Drive-EBike/blob/main/Pictures/Full_Bike_Side.jpg?raw=true)

## Parts list
Motor: [TMotor U13 100KV](https://store.tmotor.com/goods.php?id=333)

Motor Controller: [Generic 48V-72V 1000W Ebike Motor Controller ~$30](https://www.amazon.com/dp/B09ZKWG9WM)

Battery: [6x 3s 5200mAh LiPo Batteries](https://www.amazon.com/5200mAh-Battery-Connector-Airplane-Helicopter/dp/B07L6221YZ)

Throttle: [Generic Resistive Thumb Throttle](https://www.amazon.com/gp/product/B08CGC96X2)

Belt: [5M timing belt 1600mm pitch 15mm width](https://www.gprindustrial.com/en/5mm-pitch-5m-timing-belts/10526-1600-5M-15-htd-timing-belt.html)

Motor Pulley: HTD 5M 20T 10mm bore, 15mm width

## Design Notes
### Story
You may be asking, why in the world anyone would design an EBike like this. Well I can explain. It all started with a desire to convert my Diamondback Edgewood bike into an EBike. For some reason I am obsessed with doing DIY projects with the lowest possible budget. I started looking and thinking about the cheapest possible way to convert my bike. I considered just buying a simple 750 watt hub motor conversion kit with a 48V 10Ah battery, this is what any sane person should do. However I wanted more, I wanted something custom and unique with less limitations. I started looking for other options.
### Main Inspiration
[Tom Stanton "Building an Electric Bike"](https://www.youtube.com/watch?v=1pm1RtCuE3A)
This video by Tom Stanton helped me a lot while designing this bike.
### CAD
The pulley, motor mounts, and battery box were designed in fusion 360 and 3D printed in PETG with very high infill.
![](https://github.com/DevanMetz/DIY-Mid-Drive-EBike/blob/main/Pictures/CAD_Assembly.jpg?raw=true)
I made some careful measurements of the bike frame and designed the parts around it.
### Speedometer?
I created a speedometer with an ESP 32 OLED dev board. The ESP32 communicates with the motor controller and calculates the speed, and displays some important metrics like power usage, battery voltage, and odometer. The ESP32 was programmed with Arduino code. This will also be used to control some LED light strips mounted to the seat stays.
![](https://github.com/DevanMetz/DIY-Mid-Drive-EBike/blob/main/Pictures/ESP32_Dash_Example.jpg?raw=true)