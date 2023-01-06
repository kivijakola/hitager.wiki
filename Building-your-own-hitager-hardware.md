The hitager RFID reader consists of two basic parts:
- Arduino master controller (hitaguino)
- RFID board

# Building Arduino master controller

# Building RFID board
Hitager is designed for using a NXP PCF7991 base station IC. To build your own RFID board, almost every available PCB with PCF7991 can be used. Your can for example get a transponder reader from a car or buy a locksmith transonder tool like Hitag2 v3.1.

Below you find some example hardware, which users successfully used with hitager. There are also some hints about the necessary modifications:

## Hitag2 v3.1

## IProg RFID Adapter
* Connect to Arduino according table below:
   | Arduino Nano Pin   | PCF7991 Pin Name | IPROG D-SUB PIN |
   | :------------: | :-----------: | :-------------: |
   |        D2      |      DOUT    |         5       |
   |        D7      |      DIN     |         3       |
   |        D6      |      CLK     |         4       |
   |  D3 / D9*      |     XTAL1    |        20       |
   | GND            |      GND     |        36       |
   |   VCC / +5V    |      VDD     |        32       |
   
   \* : For Arduino Mega 2560
* Hint: Bad HF circuit quality reported [here](https://github.com/kivijakola/hitager/issues/5#issuecomment-1370158192). This may affect the reading quality.
## Renault 285909828R (A2C53185186)
![RFID Reader using Renault 285909828R](https://user-images.githubusercontent.com/3058377/208693335-318406ee-5b86-4150-9296-a36abf5338df.png)
Hint: Move the 0Ohm resistor in the red circle to the empty position right below