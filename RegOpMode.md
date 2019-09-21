RegOpMode has 7 bits from 0 to 7. The value is in binary.
![RegOpMode](https://user-images.githubusercontent.com/29994971/65371074-1fe1cc80-dc8a-11e9-9946-bd812b19b5b2.png)

From Sandeep's LoRa library, The definition of RegOpMode in hex.
![image](https://user-images.githubusercontent.com/29994971/65371099-56b7e280-dc8a-11e9-9c2c-e1a1a0d51e5d.png)

Set mode for SX1278.
* MODE_LONG_RANGE_MODE = 0x80 (hex) = 1000 0000 (Binary)
* MODE_TX = 0x03 (hex) = 11 (Binary)
* MODE_LONG_RANGE_MODE | MODE_TX = 1000 0011 (Binary)
![image](https://user-images.githubusercontent.com/29994971/65371138-bc0bd380-dc8a-11e9-91a2-8de1246a167a.png)
