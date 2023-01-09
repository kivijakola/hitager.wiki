The hitager RFID reader consists of two basic parts:
- Arduino master controller (hitaguino)
- RFID board with  [NXP PCF7991](https://www.farnell.com/datasheets/2353677.pdf)

Both parts are connected with serial interface according to following diagram:
  | PCF7991 Pin Name | Arduino Nano Pin | PCF7991 Pin Nr. |
   | :------------: | :-----------: | :-------------:|
   |      DOUT     |        D2      |      10        |
   |      DIN      |        D7      |       9        |
   |      CLK      |        D6      |       8        |
   |      XTAL1    |     D3 / D9*   |       6        |
   |      Mode     |       GND      |      5         |
   |      VSS      |       GND      |      1         |
   |      VDD      |    VCC / +5V   |      3         |

\* : For Arduino Mega 2560

# Building Arduino master controller
Supported Arduino Hardware: Arduino Nano / Arduino Mega2560

  - Download the latest Hitaguino release from the Github page
  - **Flash Arduino (Option 1):**   
    Use Avrdudess (https://github.com/ZakKemble/AVRDUDESS, ~2MB) for uploading the .hex file only (Select "Arduino" as Programmer, Select proper COM Port, Baud Rate "115200", select .hex file in "Flash" section, click Go, wait until programming finished)
 
   - **Flash Arduino (Option 2):**   
   Open the .ino file in your arduino IDE, compile & upload it to the board  
     
   **Hint:** It might be necessary to press and release the reset button on the araduino board shortly before upload process starts.
# Building RFID board
Hitager is designed for using a NXP PCF7991 base station IC. To build your own RFID board, almost every available PCB with PCF7991 ([Link to Datasheet](https://www.farnell.com/datasheets/2353677.pdf)) can be used. 
Your can for example get a transponder reader from a car or buy a locksmith transonder tool like Hitag2 v3.1 or ZedBull.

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