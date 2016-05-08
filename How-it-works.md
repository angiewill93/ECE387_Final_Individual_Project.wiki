In the program, the Arduino read the pot value on the analog port A0 from the TEA5767 and then convert the value read to a frequency between 87.5 and 108 Hz. Then the value of the frequency is transmitted into the radio module and being used to tune the radio, through the command radio. Finally users can hear the sound produced by the speaker which is connected to the audio output port of the TEA5767.

`// Calculate the new frequency`  

`frequency = ((double)valor_pot * (108.0 - 87.5)) / 1024.0 + 87.5;`
  
`frequency = ((int)(frequency * 10)) / 10.0;`

For the frequency computing, most of the calculation method is to convert the target frequency into the module parameters. And based on the few tests, I found that the error can be controlled to 1/122 MHz which means that the the radio can turns out a channel in 98.73 MHz.

Meanwhile, I use the 1602 LCD screen to show the adjusted frequency which also let users know which is the channel they are listening at. 

`if (frequency_ant! = Frequency)`
`{`

   `lcd.setCursor ( 0 , 1 );`

   `lcd.print ( "Freq" );`

   `lcd.setCursor ( 6 , 1 );`

   `lcd.print ( "MHz" );`

   `lcd.setCursor ( 6 , 1 );`

   `lcd.print (frequency, 1 );`

   `Serial.print ( "Frequency" );`

   `Serial.println (frequency);`

   `radio.setFrequency (frequency);`

   `frequency_ant = frequency;`

    }


Reference website: _http://aguegu.net/?p=1137_



    
 