Following components are required to make this interesting game. 

1.Tiva C-series launchpad   
2.Nokia5110 LCD. (Available at amazon for 9 Euro)  
3.Green and Red LED  
4.Push buttons 
5.Resistive slider   
6.Bread board   
7.Connecting wires.   

All the component has to be connected as per the following connection.     

******************Hardware connection****************************************  
Blue Nokia 5110
 ---------------  
 Signal        (Nokia 5110) LaunchPad pin  
 Reset         (RST, pin 1) connected to PA7  
 SSI0Fss       (CE,  pin 2) connected to PA3  
 Data/Command  (DC,  pin 3) connected to PA6  
 SSI0Tx        (Din, pin 4) connected to PA5  
 SSI0Clk       (Clk, pin 5) connected to PA2  
 3.3V          (Vcc, pin 6) power  
 back light    (BL,  pin 7) ground, consists of 4 white LEDs which draw ~80mA total    
 Ground        (Gnd, pin 8) ground  
  
 Push-button ---------------  
 Button PB6 positive Logic  
  
 Position slider(Resistive pot slider)---------------  
 slider PD2 (connected to ADC pin, voltage varies from 0 to 3.3V)  
  
 Status LED ---------------  
 RED    PC6 (shows stop sign)  
 GREEN PC7 (Shows go sign)  

FreeRTOS ported on TM4C123gxl board is being used to create this project. This project is compiled with "ARMCC" compiler in Keil IDE. You can download the Tiva C series launchpad evolution board examples from the [TI website](http://www.ti.com/tool/sw-ek-tm4c123gxl). In the sub-directory "TivaWare_C_Series-2.1.2.111\examples\boards\ek-tm4c123gxl\", you will find "Freertos_demo" folder. You can use this project to migrate easily on this game project. Nevertheless all the required header files are included here. But still there are some dependencies on included library like startup file and register definitions and therefore you have to work with TI libraries. All the hardware configuration is done with register level programming and no direct API is being used. So you can easily understand the whole process what is exactly happening at the back end.      

20kB of RAM is being allocated as a heap memory to FreeRTOS. If you want to improve this game than you may have to add some additional code and tasks. To change the heap memory, see inside "FreeRTOSConfig.h".   

Code files are properly commented but still follow below description to understand code more properly. 
Game_engine.c - This is the "main" file for the project. All the global variables and tasks are created here.   

Task1.c, Task2.C, Task3.C, Task4.C - These are the task files. Every task has special function and proper priority is being assigned.    

LED_init.c - This file has a initialization rituals to configure port pin as GPIO for LEDs.  

Slider.c - This file initialize the ADC pin used to reads voltage from resistive slider. 

Push_button.c - This file has a function to configure GPIO pin as input and generate interrupt on the button press. 

Other information related to the program is mentioned as a comment in an individual file. 

few glimpse of how this game looks on LCD. Check out the demo video ![here](https://www.youtube.com/watch?v=HWaAyOD73lk). 

![](https://cloud.githubusercontent.com/assets/17572062/13862722/00b6e39e-ecbb-11e5-8138-87f6a243d4ee.jpg)
![](https://cloud.githubusercontent.com/assets/17572062/13862723/00ba7978-ecbb-11e5-87cb-3bb3bc78743f.jpg)
![](https://cloud.githubusercontent.com/assets/17572062/13862721/00b486d0-ecbb-11e5-9f3a-257616895fe6.jpg) 



