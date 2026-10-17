[Adafruit bq25185](https://www.adafruit.com/product/6091) DC charger for solar panel and Lithium-ion/Lithium-poly batteries.


```
                                  To battery
                                    -  +
             +--------------------+------+---------------------+
             |                    |JST-PH|                     |
             |                    +------+                     |
             |                                                 |
----->     +-+-+                                     +---------+
Charge     | U |                                     |  screw  | -----> 
battery    | S |              Adafruit bq25185       |terminal + GND          
with USB-C | B |                                     |  block  + 5v output to Raspberry Pi
Cable      | C |                                     |         | ----->
----->     +-+-+                                     +---------+
            |                                                  |
            |       ◘    ◘    ◘    ◘    ◘    ◘    ◘    ◘       |
            |      VIN  VU   D-   D+   GND  BAT  5v   EN       |  
            +-------+-------------------+----------------------+
                    |                   |
                    |                   |
                    v                   v
                   to                  to
                  solar               solar
                  panel               panel
                  output              ground
                (18v max) 

```