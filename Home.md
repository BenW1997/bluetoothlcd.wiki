Welcome to the bluetoothlcd wiki!
# Introduction
This project uses the Arduino Uno R3 microcontroller to print out a number. The number that it prints out is determined by the hex number sent to the Arduino via Bluetooth. 

# Parts
1. Arduino Uno R3
2. HC-05 module
3. LED
4. 220 Ohm resistor
5. Android device
6. 16x2 LCD 
7. Potentiometer
8. [Bluetooth Terminal for HC-05 App](https://play.google.com/store/apps/details?id=project.bluetoothterminal&hl=en)

# Sensor Technology
## HC-05
This bluetooth module uses Bluetooth v2.0. The range is 30 ft. and can transmitt at a speed of 1Mbps. It is powered by a 5V power source.

## LCD
The LCD has a display of 16 columns by 2 rows. Each thing has 5 by 8 pixels. It uses a 5V DC power source to light use the LCD and backlight. The potentiometer is then used to control the contrast on the display. 

# Setup 
The way the Arduino was set up is shown in the picture below for the bluetooth portion excluding the LED and resistor.

![](https://301o583r8shhildde3s0vcnh-wpengine.netdna-ssl.com/wp-content/uploads/2016/05/ABB2-min.jpg)

The LCD was then connected the same as the image below.

![](https://cdn.instructables.com/F8V/CBXF/IBHRMUOP/F8VCBXFIBHRMUOP.LARGE.jpg)

After everything is connected it should look something like this:

![](https://goo.gl/photos/LawWuc9bAG3k9eTy7)