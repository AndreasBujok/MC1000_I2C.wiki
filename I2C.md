# I2C

__Table of content__

- [OVERVIEW](#overview)
- [FUNCTION](#function)
- [SALEAE](#saleae)


## OVERVIEW<a id="overview"></a>

The 8039 Assembler file [i2c.src](https://github.com/AndreasBujok/MC1000_I2C/tree/master/i2c.src) is an bitbanging Proof of Concept for an i2C-bus by the MC1000 PCB.

## FUNCTION<a id="function"></a>

The Mainboard has some DIP-Switches (German: "*Mäuseklavier*") for multiple purposes.   
Two of them (**S1** and **S2**) are only for binary pattern, recognized by an SN74145 BCD-to-Decimal Decoder.
  
![FUNCTION](image/Sw1_sw2.jpg "SW1 SW2")

The decoder will be addressed by **P10-P13** (74145 Pin A-D) from the uC 8039 and the output (0-11) will be recognized the condition of connectors within of **SW1** and **SW2** by the uC 8039 pin **T1**. A closed switch will be seen as **LOW** and an open switch will be seen as a **HIGH**.

![FUNCTION](image/circuit_SW1_SW2.jpg "Circuit")
![FUNCTION](image/SN74145.jpg "SN74145 logic")

For the Proof of Concept **SW1** will be used for the Adress and **SW2** for the data, wich are send by the I2C routine. 

![FUNCTION](image/i2c.jpg "I2C")

[Top](#overview)

## SALEAE<a id="saleae"></a>

See the [**SALEAE**](https://github.com/AndreasBujok/MC1000_I2C/tree/master/saleae) logicdata files for the Assembler file within the [**MC1000_I2C**](https://github.com/AndreasBujok/MC1000_I2C/tree/master/saleae) repository.

[Top](#overview)