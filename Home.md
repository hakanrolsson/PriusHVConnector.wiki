
Plug and Play interface board to connect the open inverter board to a Gen2 Toyota Prius without any modifications of the car

![HVConnectorDiagram](https://github.com/hakanrolsson/PriusHVConnector/blob/main/HVConnectorDiagram.jpg)

# Shopping list
1) https://en.wikipedia.org/wiki/Toyota_Prius_(XW20)
2) https://www.ebay.com/sch/i.html?_from=R40&_nkw=toyota+prius+1.5+hybrid+hv+control+unit&_sacat=0&_sop=15
3) https://github.com/hakanrolsson/PriusHVConnector
4) https://openinverter.org/shop/index.php?route=product/product&product_id=63
5) connectors 90980-12428, 90980-12429, 90980-12430 and 90980-12431 with 500mm pig tails (try and buy item no 2 toyota prius 1.5 hybrid hv control unit with connectors if possible) 
6) Some cables, switches and relays 

# Connectors

| Name | Connector | Description | Hybrid Vehicle Control ECU | openinverter controller ECU | openinverter controller VCU | Other |
|------|-----------|-------------|----------------------------|-----------------------------|-----------------------------|-------|  
|NODD|24C|Converter|||||
|VLO|31C|Converter|||||
|MREL|4C|start Inverter, 12v Converter and IGCT to Battery ECU|7A|||Connected to 7A IGSW|
|SPDI|19A|Combination Meter||||TODO|
|ST2|5A|Power Source Control|5A|Pin#09|Pin#09|| 
|RDY|28A|Power Source Control|28A|||TODO|
|STP|3B|Stop Light (Pedal On)||Pin#10|Pin#10||
|ST1-|2B|Stop Light (Pedal Off)|||||
|IMI|18A|Transponder Key Computer|18A|||TODO|
|IMO|26A|Transponder Key Computer|26A|||TODO|
|IGSW|7A|Ignition|4C|||Connected to 4C MREL|
|EVSW|27A|Ev Switch (Ground)||||TODO|
|GO|13C|Engine ECU|||||
|NEO|12C|Engine ECU|||||
|CANL|9A|Junction Connector||Pin#17|Pin#17||
|CANH|8A|Junction Connector||Pin#18|Pin#18||
|GND1|1A|Body Ground|1A||||
|GND2|4A|Body Ground|4A|Pin#19|Pin#19|EP1, EP2|
|TC|6A|ODB connector||||TODO|
|BATT|6B|Battery|6B|||||
|+B2|6C|12v 20A MREL turns on|6C|Pin#20|Pin#20|Power to contactor relays|
|+B1|7C|12v 20A MREL turns on|7C||||
|PPOS|10D|Transmission Control ECU|10D|||TODO|
|CON3|3C|System Main Relay Negative||||Connected to 6C +B2|
|CON2|2C|System Main Relay Positive||||relay K2 connected to Pin#15 on OI ECU, see [CON1/CON2 relays](CON1-CON2-relays)|
|CON1|1C|System Main Relay Pre Charge||||relay K1 connected to Pin#16 on OI ECU, see [CON1/CON2 relays](CON1-CON2-relays)|
|EP1|27C|Accel Position Sensor||||GND2|
|EP2|35C|Accel Position Sensor||||GND2|
|VPA2|34C|Accel Position Sensor||Pin#08|||
|VCP2|33C|Accel Position Sensor||Pin#06|||
|VPA1|26C|Accel Position Sensor||Pin#07|||
|VCP1|25C|Accel Position Sensor||Pin#06|||
|MUU|9B|Inverter||Pin#28|||
|MVU|10B|Inverter||Pin#29|||
|MWU|11B|Inverter||Pin#30|||
|GINV|23B|Inverter||GND2||On older boards this was pin 32, but pin 32 is CSDN on 1.4 boards|
|MIVT|19B|Inverter||Pin#26|||
|MSDN|8B|Inverter||||Connected to 6C +B2|
|MFIV|18B|Inverter||||Connected to 6C +B2|
|OVH|22B|Inverter|||||
|MIVA|30B|Inverter||Pin#22|||
|MIVB|21B|Inverter|||||
|MIWA|29B|Inverter||Pin#24|||
|MIWB|20B|Inverter|||||
|VH|26B|Inverter||Pin#25|||
|GUU|15B|Inverter|||||
|GVU|14B|Inverter|||||
|GWU|13B|Inverter|||||
|GIVT|27B|Inverter|||||
|GSDN|16B|Inverter|||||
|GFIV|35B|Inverter|||||
|GIVA|34B|Inverter||Pin#21|||
|GIVB|33B|Inverter|||||
|GIWA|32B|Inverter||Pin#23|||
|GIWB|31B|Inverter|||||
|OVL|22C|Inverter|||||
|FCV|20C|Inverter|||||
|VL|30C|Inverter|||||
|CPWM|10C|Inverter||Pin#31||1.4 board: connect directly to Pin#31. Older boards: also a 470 Ohm resistor to 12V, see [CPWM](CPWM)|
|CSDN|9C|Inverter||Pin#32||1.4 board: connect directly to Pin#32. Older boards: Pin#15 and via a 470 Ohm resistor to Pin#20(+B2), see [CSDN](CSDN)|
|CT|21C|Inverter|||||
|GCNV|8C|Inverter||||GND2|
|ILK|1B|Inverter Interlock Switch||||TODO|
|GRF|27D|M1|||||
|GRFG|26D|M1|||||
|GSN|22D|M1|||||
|GSNG|21D|M1|||||
|GCS|23D|M1|||||
|GCSG|24D|M1|||||
|MRF|34D|M2||Pin#04|||
|MRFG|33D|M2||Pin#05|||
|MSN|20D|M2||Pin#03|||
|MSNG|19D|M2||Pin#02|||
|MCS|32D|M2||Pin#01|||
|MCSG|31D|M2||Pin#02|||
|MMT|18D|M2|||||
|MMTG|28D|M2|||||
|OMT|30D|M2|||||
|OMTG|29D|M2|||||
|ASiG|16C|Circuit Breaker Sensor||||TODO|
|AS1|15C|Circuit Breaker Sensor||||TODO|
|VSX4|30A|Shift Lever Position Sensor|30A||||
|VCX4|31A|Shift Lever Position Sensor|31A||||
|VSX3|23A|Shift Lever Position Sensor|23A||Pin#07||
|VCX3|21A|Shift Lever Position Sensor|21A||||
|VSX2|24A|Shift Lever Position Sensor|24A||||
|E2X2|14A|Shift Lever Position Sensor|14A||||
|VCX2|16A|Shift Lever Position Sensor|16A||||
|VSX1|25A|Shift Lever Position Sensor|25A||Pin#08||
|E2X1|15A|Shift Lever Position Sensor|15A||||
|VCX1|17A|Shift Lever Position Sensor|17A||Pin#06||
|ABFS|20A|Airbag Sensory Assembly||||TODO|
|P1|17B|Main Switch (Parking Switch)||Pin#09|Connected to Pin#09 and via a 3.3K Ohm pull up resistor connect to B2+(Pin#20)||
|CCS|13A|Combination SW (Cruise Control)||||TODO|
|WP|5C|AC W/P Relay||Pin#15|||
|STB|25B|Inverter (AC)||||TODO|
|ET1|24B|Inverter (AC)||||TODO|
|ITE|14C|Inverter (AC)||||TODO|
|CLK|17C|Inverter (AC)||||TODO|
|PCON|9D|Transmission Control ECU|||Connected to Pin#31 and via a 470 Ohm resistor to Pin#20(+B2)||

# Links
https://openinverter.org/forum/viewtopic.php?f=14&t=701&start=80

https://openinverter.org/wiki/Toyota_Prius_Gen2_Board

http://www.eaa-phev.org/wiki/Prius_PHEV_TechInfo#CAN_Tools