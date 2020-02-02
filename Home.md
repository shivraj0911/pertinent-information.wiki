# Pertinent Information
## What is decorative?
serving to make something look more attractive; ornamental.
## Need statement 
Jayanthi electronics is into the business of producing indoor decorative. Customer survey report of the company shows that people get more attracted towards decoratives that have intricate moving mechanisms and displays different patterns of light and colour.
## Actual problem 
Normal lights are not attractive enough to catch customer attention.
## Sources searched
•	https://www.instructables.com/id/Led-Cube-8x8x8/         
•	https://www.engineersgarage.com/         
•	https://forum.arduino.cc/        
•	https://www.youtube.com/?gl=IN&tab=r1       
•	https://create.arduino.cc/           
•	https://tutorial45.com/            
•	https://create.arduino.cc/projecthub/TheTNR/make-a-huge-led-cylinder-8-x-4-x-16-with-arduino-49a87dref=tag&ref_id=led&offset=4        
•	https://create.arduino.cc/projecthub/jiripraus/arduinoflake-139a82?ref=tag&ref_id=led&offset=15           
•	https://www.instructables.com/id/Led-Cube-8x8x8/         


## Existing decorative items:
###1.  DIY Led Cylinder       
There are many circuits in the internet made with a led. One of them is led cube. The lots of led cubes in our research is quite high. So, we wanted it to be a little different. And let's make a cylinder, not a cube. So, our led cylinder consists of 8 layers. Each floor has 4 circles. and there are 16 leds in each circle. Totally 8*4*16 equal is 512 leds.

![](https://www.arduino-tech.com/wp-content/uploads/2018/07/b9ff103c-8b5f-4d01-a722-4b00a19ac8ee.jpg)

### 2.Snowflake      
The snowflake consists of 30 LEDs grouped into 17 independent segments which can be controlled separately by Arduino Nano microcontroller. Each of the LED group can be dimmed with PWM to create some lovely animations.

![](https://hackster.imgix.net/uploads/attachments/712154/cropped_final_snowflake_AMTzEgJooo.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

### Led cube 
It is a 3 Dimensional Cube made out of LED’s. The cube can be made in various ways out of which one of them is constructing the cube using Arduino Microcontroller. The human eye (due to persistence of vision) cannot see quick flickering of an LED if it is switched on and off very fast. Since the code on the Arduino runs very fast, our eyes think of multiple LEDs as on. This also limits the current to safe levels as at any given time only one LED is on and even if we take the average current in 1 second, it is far below the danger threshold. For example, you want to turn on the LED at the bottom left of the cube, you will provide a positive signal from the microcontroller to its layer i.e. layer 0, this will put a positive voltage on the LEDs positive pin. Then you have to instruct the microcontroller to ground the relevant column pin of that LED, this will connect the negative pin of the LED to ground and you have a complete forward biased circuit that will light up the LED.

![]((![](https://images-na.ssl-images-amazon.com/images/I/81Gu71rkYIL._SL1200_.jpg))

### Ever blooming mechanical tulip.
https://create.arduino.cc/projecthub/jiripraus/ever-blooming-mechanical-tulip-1b0323?ref=tag&ref_id=led&offset=14
This mechanical tulip will bloom into any color possible with just gentle touch of your hand. Its six petals will slowly open and light up. When petals are closed they create incredible ambient light with leaf patterns.
 Tulip consists of 6 petals each with 5 SMD white LEDs. Each petal is connected with one of the Arduino output pins. Blossom hides 7 NeoPixel RGB LEDs. From an electrical point of view, the whole flower is ground and veins in petals are a positive voltage. Petals are opened by a pushrod which is going all the way down the stem to the base. The pushrod is controlled by a movement of a small hobby servo. Small leaf on the side of the stem is connected to TTP223 touch sensor inside the base and creates a capacitive touchpad. The wooden base contains a servo motor, touch IC and Arduino Nano.

![](https://i.ytimg.com/vi/NvRck1Xt7Oc/maxresdefault.jpg)






