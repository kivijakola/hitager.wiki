In the following sections, the technical details of different RFID key types are summarized. These are mainly protocol descriptions and other properties of the different technologies.

# Hitag2
**Key Memory Layout**
 | Page Nr. | Content | Remark| 
 | :------: | :-------: | :-------------:   |
 |      0   | ID      |  Read Only          |     
 |      1   | ISK Lo  |  Default: 4D494B52  |
 |      2   | Hi      |  Default: 00004F4E  |
 |      3   | Conf  |    Also known as TMCF                |
 |      4   |   User Pg.0         |         |
 |      5   |   User Pg.1         |         |
 |      6   |   User Pg.2         |         |
 |      7   |   User Pg.3         |         |
* Each page contains 4 byte of data
* ID can always be read (even without knowledge of ISK Hi and Lo)
* Pg. 1...7 can only be read if ISK Hi&Lo are known. ISK is used to decrypt the whole communication datastream between key and reader. If ISK is wrong, key would not respond. Thus, correct ISK needs to be entered into the reader tool prior to any successful communication

Details on the protocol can be found here: [PCF7936AS_NXP.pdf](https://kivijakola.fi/projektit/wp-content/uploads/2021/01/PCF7936AS_NXP.pdf)

Hitag2 was cracked and counts as unsecure nowadays. Some interesting articles:
* [Hitag 2 Hell – Brutally Optimizing Guess-and-Determine Attacks](https://www.usenix.org/system/files/conference/woot18/woot18-paper-verstegen.pdf)
* [TR18_NGI_BR_Cracking-hitag2-crypto.pdf](https://troopers.de/downloads/troopers18/TR18_NGI_BR_Cracking-hitag2-crypto.pdf)
* [Gone in 360 Seconds: Hijacking with Hitag2](https://www.usenix.org/system/files/conference/usenixsecurity12/sec12-final95.pdf)

## BMW EE Extension
* BMW keys for CAS2/CAS3 use an extension based on Hitag2 protocol (roughly cars from ~2006-2011)
* Provide extra memory (512byte / 1024byte), which contains e.g. remote crypto data, mileage, VIN ...
* Used NXP RFID Transponders: PCF7944, PCF7945, PCF7953

