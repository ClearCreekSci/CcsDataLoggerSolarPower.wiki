# [Adafruit bq25185](https://www.adafruit.com/product/6091)


```
                                  To battery
                                    -  +
             +--------------------+------+---------------------+
             |                    |JST-PH|                     |
             |                    +------+                     |
             |                                                 |
----->     +-+-+                                     +---------+
Charge     | U |                                     |  screw  | -----> 
battery    | S |                                     |terminal + GND          
with USB-C | B |                                     |  block  + 5v output to Raspberry Pi
Cable      | C |                                     |         | ----->
----->     +-+-+                                     +---------+
            |                                                  |
            |       ◘    ◘    ◘    ◘    ◘    ◘    ◘    ◘       |
            |      VIN  VU   D-   D+   GND  BAT  5v   EN       |  
            +-------+-------------------+----------------------+
                    |                   |
                    |                   |
                    +                   +
                   to                  to
                  solar               solar
                  panel               panel
                  output              ground
                (18v max) 

```