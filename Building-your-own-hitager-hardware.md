The hitager RFID reader consists of two basic parts:
- Arduino master controller (hitaguino)
- RFID board with  [NXP PCF7991](https://www.farnell.com/datasheets/2353677.pdf)

The follwing two chapters provide descriptions for build your own reader.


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
You can for example get a transponder reader from a car or buy a locksmith transonder tool like Hitag2 v3.1 or ZedBull.

**Connection table:**
 | PCF7991 Pin Name | PCF7991 Pin Nr. |Arduino Nano Pin | 
   | :------------: | :-----------: | :-------------:|
   |      DOUT     |     10         |        D2      |     
   |      DIN      |      9         |        D7      |
   |      CLK      |      8         |        D6      |
   |      XTAL1    |      6         |     D3 / D9*   |
   |      Mode     |      5         |       GND      |
   |      VSS      |      1         |       GND      |
   |      VDD      |      3         |    VCC / +5V   |

\* : For Arduino Mega 2560

* Connecting D3 is only required if the ABIC is not supplied with clock source (e.g. Crystal Oscillator) on the PCB. In this case, Arduino's clock output can be used.  
* Separately connecting GND is only required if GND is not already connected via USB. In this case connect Arduino GND to PCB GND
* If tool already containing a µC is reused (like ZedBull), it is necessary to "deactivate" it e.g. by tying the mikro's reset pin to GND

**Footprint NXP PCF7991 Base Station IC:**

<img src="https://github.com/kivijakola/hitager/blob/main/documentation/PCF7991_Footprint.JPG" width=20% height=20%>


## Example Hardware:

Below you find some example hardware which users successfully used with hitager. You can also find some hints about the necessary modifications:

### Hitag2 v3.1

* Connect Arduino according to table
* Do not connect D3, as clock source is already present at the PCB
* In order to stop the µC interfering with the ABIC, it must be held in Reset. This can be done by connecting µC's reset pin to GND
* Connect the tool via USB in order to power it (wiring GND not necessary as it is provided by USB port)
### IProg RFID Adapter
 - Adapter can be used without any modification on the PCB
 - Connect to arduino according to table below:<br>
   | Arduino Nano Pin   | PCF7991 Pin Name | IPROG D-SUB PIN |
   | :------------: | :-----------: | :-------------: |
   |        D2      |      DOUT    |         5       |
   |        D7      |      DIN     |         3       |
   |        D6      |      CLK     |         4       |
   |  D3 / D9*      |     XTAL1    |        20       |
   | GND            |      GND     |        36       |
   |   VCC / +5V    |      VDD     |        32       |
   
   \* : For Arduino Mega 2560

     
    
      Schematic of the Iprog PCB:<br>
      <a href="https://user-images.githubusercontent.com/82545992/183724661-752b45e0-bc28-4f21-9efb-90c9170f3230.png"><img src="https://user-images.githubusercontent.com/82545992/183724661-752b45e0-bc28-4f21-9efb-90c9170f3230.png" width=30% height=30%></a>
  
  Hint: Bad HF circuit quality reported [here](https://github.com/kivijakola/hitager/issues/5#issuecomment-1370158192). This may affect the reading quality.
### Renault 285909828R (A2C53185186)
![RFID Reader using Renault 285909828R](https://user-images.githubusercontent.com/3058377/208693335-318406ee-5b86-4150-9296-a36abf5338df.png)
Hint: Move the 0Ohm resistor in the red circle to the empty position right below