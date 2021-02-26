
# I2C_LCD

__Table of content__

- [OVERVIEW](#overview)
- [PORTEXPANDER](#pcf8574)
- [LCD INITIALIZATION](#lcd_init)
- [LCD DISPLAY](#lcd_display)
- [SALEAE](#saleae)
- [ADDRESS](#address)
- [DATA](#data)
- [STOP](#stop)
- [LCD](#lcd)

## OVERVIEW<a id="overview"></a>

The 8039 Assembler file [i2c_lcd.src](https://github.com/AndreasBujok/MC1000_I2C/tree/master/i2c_lcd.src) is an example to write text on a LCDisplay (4bit addressing) with an i2C protocol. The interface between I2C and the 4bit parallel data will be managed by an globasl I21C portexpander [pcf8574](https://github.com/AndreasBujok/MC1000_I2C/tree/master/datasheet). 

## PORTEXPANDER<a id="pcf8574"></a>

The I2C portexpander has an 8bit bidirectional GPIO port and a 3bit address.  
The I2C Addresspins are connected with pullup-resistors, without changing the  
**write default address** are **01001110** = **$4E**.

![pcf8574](image/pcf8574_addressing_HHH.jpg "I2C adress")

![pcf8574](image/pcf8574_addressing.jpg "I2C adress")

On the internet i found diversity circuits between portexpander and LCD connections.  
I bought mine from [AZ-Delivery](https://www.az-delivery.de/products/kopie-von-hd44780-2004-lcd-display-bundle-4x20-zeichen-gruen?_pos=1&_sid=d16410b32&_ss=r).

-------------
**Port connections**
| Expander | LCD | Remark for LCD |
| :----: | :----: | :--- |
| P10 | RS  | Register Select |
| P11 | R/<span style="text-decoration:overline">W</span> | Read (high) or <span style="text-decoration:overline">Write (low)</span> mode|
| P12 | E  | Enable Display (data must be valid on falling edge) |
| P13 | K  | LCD background light |
| P14 | DB4  | Databit 0 (4bit mode) |
| P15 | DB5  | Databit 1 (4bit mode) |
| P16 | DB6  | Databit 3 (4bit mode) |
| P17 | DB7  | Databit 4 (4bit mode) |

  

## LCD INITIALIZATION<a id="lcd_init"></a>

[**LCD 4bit initsequence**](https://github.com/AndreasBujok/MC1000_I2C/tree/master/datasheet/LCD_4-bit_Initialization.pdf)  
http://web.alfredstate.edu/faculty/weimandn/lcd/lcd_initialization/lcd_initialization_index.html

## LCD DISPLAY<a id="lcd_display"></a>
http://web.alfredstate.edu/faculty/weimandn/lcd/lcd_addressing/lcd_addressing_index.html


------------------

[Top](#overview)

## SALEAE<a id="saleae"></a>


[Top](#overview)

## ADDRESS<a id="address"></a>
![ADDRESS](image/i2c_address.jpg "Addressing")


[Top](#overview)

## DATA<a id="data"></a>
![DATA ](image/i2c_data.jpg "data")


[Top](#overview)

## STOP<a id="stop"></a>
![STOP](image/i2c_end.jpg "data and stop")


[Top](#overview)

## LCD<a id="lcd"></a>
![LCD](image/lcd.jpg "LCD")


[Top](#overview)

![OVERVIEW](image/i2c_overview.jpg "Overview")
![OVERVIEW](image/i2c_lcd.jpg "Overview")