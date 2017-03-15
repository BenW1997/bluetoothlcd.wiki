# Bluetooth

The code below shows the base code I used to get the Bluetooth portion to work. I kept everything in the code except for the code within the "IF" block. I changed this to print out something depending on the incoming Bluetooth signal. 

    char data = 0;                //Variable for storing received data
    void setup() 
    {
      Serial.begin(9600);         //Sets the data rate in bits per second (baud) for serial data transmission
      pinMode(13, OUTPUT);        //Sets digital pin 13 as output pin
    }
    void loop()
    {
      if(Serial.available() > 0)  // Send data only when you receive data:
      {
        data = Serial.read();      //Read the incoming data and store it into variable data
        Serial.print(data);        //Print Value inside data in Serial monitor
        Serial.print("\n");        //New line 
        if(data == '1')            //Checks whether value of data is equal to 1 
          digitalWrite(13, HIGH);  //If value is 1 then LED turns ON
        else if(data == '0')       //Checks whether value of data is equal to 0
          digitalWrite(13, LOW);   //If value is 0 then LED turns OFF
      }                            
 
    }

# LCD

This base code I used for the LCD portion. I copied the first few lines of code to initialize the LCD and LCD library. The other code I adjusted so that it worked the way I wanted it to for my code. A majority of this portion was put in the "IF" block. 

    #include <LiquidCrystal.h>

    // initialize the library with the numbers of the interface pins
    LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

    void setup() {
      // set up the LCD's number of columns and rows: 
      lcd.begin(16, 2);
      // Print a message to the LCD.
      lcd.print("Hello World!");
    }

    void loop() {
     // set the cursor to column 0, line 1
      // (note: line 1 is the second row, since counting begins with 0):
      lcd.setCursor(0, 1);
      //Print a message to second line of LCD
      lcd.print("Codebender");
    }