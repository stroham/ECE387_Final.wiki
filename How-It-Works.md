First lets start with the code that gets the color sensor to return the values. The color sensor needs to return three values to make it effective, a red frequency, green frequency and blue frequency. This code takes in the values from the sensor by setting the s2 and s3 pins to high or low to determine what color to read(see chart). The code then reads in the frequency using pulseIn. After that the value is re mapped to get numbers between 0 and 255. Next the value is printed to the serial monitor. This is repeated for each color. (This general color sensing was modified from something I found Online, I was unable to find it again) 
  
       digitalWrite(S2,LOW);
      digitalWrite(S3,LOW);
 
      frequencyR = pulseIn(sensorOut, LOW);
      //Remaping the value of the frequency to the RGB Model of 0 to 255
      frequencyR = map(frequencyR, 25,72,255,0);
      // Printing the value on the serial monitor
      Serial.print("R= ");//printing name
      Serial.print(frequencyR);//printing RED color frequency
      Serial.print("  ");
      //delay(100);
      // Setting Green filtered photodiodes to be read
      digitalWrite(S2,HIGH);
      digitalWrite(S3,HIGH);
      // Reading the output frequency
      frequencyG = pulseIn(sensorOut, LOW);
      //Remaping the value of the frequency to the RGB Model of 0 to 255
      frequencyG = map(frequencyG, 30,90,255,0);
      // Printing the value on the serial monitor

      Serial.print("G= ");//printing name
      Serial.print(frequencyG);//printing RED color frequency
      Serial.print("  ");
      //delay(100);
      // Setting Blue filtered photodiodes to be read
      digitalWrite(S2,LOW);
      digitalWrite(S3,HIGH);
      // Reading the output frequency
      frequencyB = pulseIn(sensorOut, LOW);
      //Remaping the value of the frequency to the RGB Model of 0 to 255
      frequencyB = map(frequencyB, 25,70,255,0);
      // Printing the value on the serial monitor

      Serial.print("B= ");//printing name
      Serial.print(frequencyB);//printing RED color frequency
      Serial.println("  ");  
  
Instead of just getting a single value an average of three values was take in attempt to get more accurate readings. To do this the first part was looped three times and each time the frequencies were saved into an array. Then the average of these arrays were calculated by adding the elements and dividing by 3. Finally the average was printed to the monitor.  
  
      // in the loop
      delay(100);
      valR[n] = frequencyR;
      valG[n] = frequencyG;
      valB[n] = frequencyB;
      n = n+1;
      delay(1000);
      }
      //out of the loop
      aveR = (valR[0] + valR[1] + valR[2])/3;
      aveG = (valG[0] + valG[1] + valG[2])/3;
      aveB = (valB[0] + valB[1] + valB[2])/3;
      Serial.print("aveR= ");
      Serial.println(aveR);
        Serial.print("aveG= ");
      Serial.println(aveG);
        Serial.print("aveB= ");
      Serial.println(aveB);
      n = 0;  
  
Now that the values were taken and the averages were calculated ranges need to be established. This was done by taking measurements and recording them to see what values each color produces. After that these values were used in if statements where the correct will print out.  
  
        if (frequencyR > 130 && frequencyR<170 && frequencyG > 125 && frequencyG < 165 && frequencyB >140 && frequencyB < 
    180 ){
       Serial.println("Ph = 5");
       lcd.setCursor(0,1);
       lcd.print("Ph is 5");
       delay(1000);
        }
            if (frequencyR > 104 && frequencyR<154 && frequencyG > 135 && frequencyG < 165 && frequencyB >150 && 
    frequencyB < 190 ){
       Serial.println("Ph = 6");
       lcd.setCursor(0,1);
       lcd.print("Ph is 6");
       delay(1000);
            }    
  
The last part talk about is the interrupt for the button. In the setup there is an attachInterrupt command witch will wait for the button press to execute the code in the pin_ISR function.  
  
    void setup() {
      lcd.begin(16,2);
      pinMode(ledPin, OUTPUT);
      pinMode(S0, OUTPUT);
      pinMode(S1, OUTPUT);
      pinMode(S2, OUTPUT);
      pinMode(S3, OUTPUT);
      pinMode(sensorOut, INPUT);
      pinMode(buttonPin, INPUT);
      attachInterrupt(0,pin_ISR, CHANGE);  
    
  ![table](http://howtomechatronics.com/wp-content/uploads/2016/05/TCS230-Color-Sensor-Frequency-Scaling-Photodiode-Type-Table.png)

     
  
  