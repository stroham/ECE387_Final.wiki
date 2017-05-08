This project utilizes three major components, of course the arduino, a color sensor and a LCD. There is also a push button to take the measurements at the desired time.  

The color sensor utilizes several digital pins on the arduino and the setup is shown below. The s0 through s3 pins are what connect to the digital pins. Of course there is ground and power. An output witch also goes to a digital pin. Finally there is a pin for the LEDs.   
  
 ![color sensor](https://s-media-cache-ak0.pinimg.com/originals/40/66/aa/4066aa803236d1b0b206c5a4b953434a.png)  
  
Next is the LCD. It too utilizes several digital pins as seen below. In this case these are not all the same pins used for the project because the color sensor used many of the pins so the pins for the LCD were rearranged compared to the image. The LCD uses Pins to communicate the information and it also has pin such as a read and wright and also an enable pin.  
    
![LCD](http://www.hobbyist.co.nz/sites/default/files/WeatherStation/Arduino_LCD_interface_bb.jpg)  
  
Finally there is a push button used for the project. This is so that the user can take a measurement at the time they want. This is simply hooked up to ground and power and also to a digital pin. You can see in the code that the button utilizes an interrupt rather than pulling.   


  