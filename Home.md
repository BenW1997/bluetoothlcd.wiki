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

![](https://lh3.googleusercontent.com/H1_CoMuTIIfUvxe-m5OLvoZdW3RxZD3m9BlTz8mg4vog6krV4z8XS9-bXfa5dP-G7rc9MLvXLLX-ZAodEDaIwndLHgFcdVXumxqL3riwS5ANw4kihd0tFZT7kR0BTkCFHTRFhb0qEGJJjG0-6ZcmD2i2tYeOqUr4q1-7yA32wASKt-jPXiLHmd1IkKI739ZsHKqYtpAs6rpnJawtkhBfuVs1N2B2G6F0ATYRr4FJ1IstaQCVm0HGtL7oRVdfeN-gT_cA8SqkMRBGkBXDs3WxvIYLg91qVJ-Oke5nzT85lqDqDVZN47k2xU5vMnvb9qWnGYjp-c4ewL8hnORLAOtqL2lUyhAW8rq8_xCNkCQ7ILahHE6XvKAlJlnwCJNrN1bvUOoIeeAc7-ZqXiR4S0fYLfNTBoqmwQ-HR1mjAVywYPt4QnXKekicsR2-bSW-7m2qeCEfb9_fkW8BMCC2x1E-o-s8JrfVujDK_FhJzXJs_X3i9dm5X4htvZbI5Gyg6ptfdsm2dYZCoUWB_mROY5zLghgiLpoBVYXTN_KWVUArcjLBqRefSxPDLWPXvyXvVZCg2RigdriIc9ZpMYpoSlXkqkoJXhdVB3lI-rEuX9s5DeuQnd4pFmCotRo94DQZcWqfv6Ets3gRrHNx2w4yG7mwPmdPgKgRDpNtMjeETWZUFQ=w864-h648-no)