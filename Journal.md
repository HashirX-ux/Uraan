# Journal

### This is Journal for Flight Controller:

#### R&D Plan
- So I am gonna build my custom flight controller from scratch. Well previously I have built keyboards, macropads and games but this is one of the porjects that to be honest kinda scares me cuz I really have absolutely no idea how a controller works and how am I even gonna build one for myself from absoluter nothing or may I say "BRICK BY BRICK"
- So My plan is to first research about how a flight controller even works before I start building my own custom one. My plan is to gather as much information as I can and then plan my future steps in accordance to my research I will do so that I will have a clear pathway on how I should Start building and ohh boy wish me luck... 

So I am gonna start researching about the components:

MCU (Acts as the brain of the chip)
So the Best mcu I could Find online to use was: STM32H743 for its h7 series. I have to start reading the datasheet of this MCU cuz I dont know how this works.. 

<img width="629" height="386" alt="image" src="https://github.com/user-attachments/assets/8edac370-19d0-4533-a12c-08481eae6ffa" />

This is the work board I found for my flight controller Bro How am I even supposed to understand ts -_- 

<img width="503" height="420" alt="image" src="https://github.com/user-attachments/assets/b747e7fe-6a89-4a5e-8fc2-54b414232bc7" />

TBH ths looks like a transformer to me 

<img width="614" height="433" alt="image" src="https://github.com/user-attachments/assets/a2368bda-881e-4add-a91a-398113786bc3" />

So I was getting many info about this thing called clock speedd and I looked it up and thing is crazy. 

<img width="887" height="112" alt="image" src="https://github.com/user-attachments/assets/fc177c62-3c59-412e-9a78-a66d9bf277a1" />

There are levels to ts tbh o_o 

<img width="552" height="118" alt="image" src="https://github.com/user-attachments/assets/c64d5d53-2416-4293-bf25-36918663127d" />

So this pin provides 168 GPIO pins for the operations and its absolutltly whats should I say? crzzzzzyyyy 

<img width="589" height="35" alt="image" src="https://github.com/user-attachments/assets/298fffc0-1232-4055-8546-ecef82bfeb93" />

So this is the pinout and I have to remember the analog and digital pins of this as it can help me assebmle the components in accordance 

<img width="431" height="329" alt="image" src="https://github.com/user-attachments/assets/a883a100-ea3f-488c-8967-cf5e40f83514" />


So I found the officail guide from the hcb on a flight controller and I hope It helps.. 
https://blueprint.hackclub.com/starter-projects/flightcontroller 

IMU (Motion Sensor)
Next Ill be moving the the IMU Unit responsible for the motion.. The one I found on the guide was ICM-45686 But The IMU I am gonna be using the CM-42688-P cause its the best one I could Find online.. 

<img width="332" height="347" alt="image" src="https://github.com/user-attachments/assets/dda0f0dc-d0e2-4f73-95ac-0b8b6825811e" />

Now for the barometers which are responsible for altitude calculation I ma seeing some like BMP310 and 580 vesions 

<img width="515" height="366" alt="image" src="https://github.com/user-attachments/assets/fe66816d-9857-42e8-8ff9-154c694098ba" />

So the Barometer I am gonna be using is going to be: 
BMP388

<img width="386" height="311" alt="image" src="https://github.com/user-attachments/assets/72e4e3d7-6c18-4c92-bc69-fc8e0a02967b" />

I gotta start reading the datasheet gng..
so this is the block diagram I found on datasheet and I gotta create the schmatic in accordance to the pinout

<img width="572" height="386" alt="image" src="https://github.com/user-attachments/assets/0e658e1d-1efa-4d39-aa5c-1dbb0dd47195" />

<img width="476" height="245" alt="image" src="https://github.com/user-attachments/assets/0ca2352c-4bab-411e-907d-688639dc1887" />

Ayo why ts microSD is expensive af -_-

<img width="954" height="434" alt="image" src="https://github.com/user-attachments/assets/db9103a8-2a9e-4721-8391-7006189f685e" />

Now its turn for the voltage regulaors cuz My MCU is literally gonna die if I feed it voltage directly form battery or from usb-c and SO for 
the IC charger I am gonna use 
BQ25750

<img width="545" height="356" alt="image" src="https://github.com/user-attachments/assets/693e3313-2c22-47b8-a2cf-49dec2fb1476" />

For the clean 5V regulator I ma gonna be using: 
TPSM365R6

<img width="584" height="331" alt="image" src="https://github.com/user-attachments/assets/aeb6b9b8-a9cf-4c3c-aeaa-049e040c5151" />

So this is the schematic diagram of this component and I am gonna use to when Ill be making the schematic of this...

<img width="443" height="209" alt="image" src="https://github.com/user-attachments/assets/f455aa22-0348-4f9f-93f4-e51f48b24552" />

I also decided to use a magnetometer for my flight controller and the best One I could find online was: 
PNI RM3100

<img width="300" height="280" alt="image" src="https://github.com/user-attachments/assets/1c9eb6ed-4119-4f01-89a2-134deb151d9a" />

I also found the user manual for this magnetometer and I checked the Applications and Implementations sec and I found the ref diagram: 

<img width="426" height="380" alt="image" src="https://github.com/user-attachments/assets/fb0e5a7e-4a7e-40ca-a8ba-c459fa9e9493" />

I am also gonna be using a diagnostic display and its gnna be a oled 0.96 inch
SSD1306 I2C module

<img width="233" height="228" alt="image" src="https://github.com/user-attachments/assets/531f7e3e-d013-49fa-8ee7-6b0b836f7f71" />

And Ill also be using An OSD (On screen display) for this project and ill be using: 
AT7456E

<img width="231" height="241" alt="image" src="https://github.com/user-attachments/assets/1aeccef2-d4d2-452f-9c43-a492be137e52" />

and I also found the datasheet and ill be using this while building the schematic: 

<img width="484" height="239" alt="image" src="https://github.com/user-attachments/assets/ab559c8e-262e-42a0-b76b-2471f472b7c1" />

<img width="470" height="236" alt="image" src="https://github.com/user-attachments/assets/9fc7546a-3317-428b-8cf7-141ed984189c" />



















