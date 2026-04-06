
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
|NODD|24C|Converter|24C|||Connected to CON2 and GND2 with voltage divider resistors to get 0 or 5V|
|VLO|31C|Converter|31C|||Not connected|
|MREL|4C|start Inverter, 12v Converter and IGCT to Battery ECU|7A|||Connected to 7A IGSW|
|SPDI|19A|Combination Meter|19A||||
|ST2|5A|Power Source Control|5A|Pin#09||| 
|RDY|28A|Power Source Control|28A||||
|STP|3B|Stop Light (Pedal On)|3B|Pin#10|||
|ST1-|2B|Stop Light (Pedal Off)|2B||||
|IMI|18A|Transponder Key Computer|18A||||
|IMO|26A|Transponder Key Computer|26A||||
|IGSW|7A|Ignition|4C||||
|EVSW|27A|Ev Switch (Ground)|27A||||
|GO|13C|Engine ECU|13C||||
|NEO|12C|Engine ECU|12C||||
|CANL|9A|Junction Connector|9A||||
|CANH|8A|Junction Connector|8A||||
|GND1|1A|Body Ground|1A||||
|GND2|4A|Body Ground|4A|Pin#19|||
|TC|6A|ODB connector|6A||||
|BATT|6B|Battery|6B|Pin#20||||
|+B2|6C|12v 20A MREL turns on|6C|||Power to contactor relays, direction and start button|
|+B1|7C|12v 20A MREL turns on|7C||||
|PPOS|10D|Transmission Control ECU|10D|Pin#09|||
|CON3|3C|System Main Relay Negative|||+B2||
|CON2|2C|System Main Relay Positive||||relay connected to Pin#16 on OI ECU|
|CON1|1C|System Main Relay Pre Charge||||relay connected to Pin#15 on OI ECU|
|EP1|27C|Accel Position Sensor|27C|||GND2|
|EP2|35C|Accel Position Sensor|35C|||GND2|
|VPA2|34C|Accel Position Sensor||Pin#08|||
|VCP2|33C|Accel Position Sensor||Pin#06|||
|VPA1|26C|Accel Position Sensor||Pin#07|||
|VCP1|25C|Accel Position Sensor||Pin#06|||
|MUU|9B|Inverter||Pin#28|||
|MVU|10B|Inverter||Pin#29|||
|MWU|11B|Inverter||Pin#30|||
|GINV|23B|Inverter|23B|Pin#32|||
|MIVT|19B|Inverter|19B|Pin#26|||
|MSDN|8B|Inverter|||+B2||
|MFIV|18B|Inverter||Pin#27|||
|OVH|22B|Inverter|22B||||
|MIVA|30B|Inverter|30B|Pin#22|||
|MIVB|21B|Inverter|21B||||
|MIWA|29B|Inverter|29B|Pin#24|||
|MIWB|20B|Inverter|20B||||
|VH|26B|Inverter|26B|Pin#25|||
|GUU|15B|Inverter|||||
|GVU|14B|Inverter|||||
|GWU|13B|Inverter|||||
|GIVT|27B|Inverter|27B||||
|GSDN|16B|Inverter|16B||||
|GFIV|35B|Inverter|35B||||
|GIVA|34B|Inverter|34B||||
|GIVB|33B|Inverter|33B||||
|GIWA|32B|Inverter|32B||||
|GIWB|31B|Inverter|31B||||
|OVL|22C|Inverter|22C||||
|FCV|20C|Inverter|20C||||
|VL|30C|Inverter|30C||||
|CPWM|10C|Inverter|10C||||
|CSDN|9C|Inverter|9C||||
|CT|21C|Inverter|21C||||
|GCNV|8C|Inverter|8C||||
|ILK|1B|Inverter Interlock Switch|1B||||
|GRF|27D|M1|27D||||
|GRFG|26D|M1|26D||||
|GSN|22D|M1|22D||||
|GSNG|21D|M1|21D||||
|GCS|23D|M1|23D||||
|GCSG|24D|M1|24D||||
|MRF|34D|M2||Pin#04|||
|MRFG|33D|M2||Pin#05|||
|MSN|20D|M2||Pin#03|||
|MSNG|19D|M2||Pin#02|||
|MCS|32D|M2||Pin#01|||
|MCSG|31D|M2||Pin#02|||
|MMT|18D|M2|18D||||
|MMTG|28D|M2|28D||||
|OMT|30D|M2|30D||||
|OMTG|29D|M2|29D||||
|ASiG|16C|Circuit Breaker Sensor|16C||||
|AS1|15C|Circuit Breaker Sensor|15C||||
|VSX4|30A|Shift Lever Position Sensor|30A||||
|VCX4|31A|Shift Lever Position Sensor|31A||||
|VSX3|23A|Shift Lever Position Sensor|23A|Pin#07|||
|VCX3|21A|Shift Lever Position Sensor|21A|||+B2|
|VSX2|24A|Shift Lever Position Sensor|24A||||
|E2X2|14A|Shift Lever Position Sensor|14A||||
|VCX2|16A|Shift Lever Position Sensor|16A||||
|VSX1|25A|Shift Lever Position Sensor|25A||Pin#08||
|E2X1|15A|Shift Lever Position Sensor|15A|||GND2|
|VCX1|17A|Shift Lever Position Sensor|17A||Pin#06||
|ABFS|20A|Airbag Sensory Assembly|20A||||
|P1|17B|Main Switch (Parking Switch)|17B||||
|CCS|13A|Combination SW (Cruise Control)|13A||||
|WP|5C|AC W/P Relay|5C|Pin#15|||
|STB|25B|Inverter (AC)|25B||||
|ET1|24B|Inverter (AC)|24B||||
|ITE|14C|Inverter (AC)|14C||||
|CLK|17C|Inverter (AC)|17C||||
|PCON|9D|Transmission Control ECU|9D||||

# Links
https://openinverter.org/forum/viewtopic.php?f=14&t=701&start=80

https://openinverter.org/wiki/Toyota_Prius_Gen2_Board

http://www.eaa-phev.org/wiki/Prius_PHEV_TechInfo#CAN_Tools