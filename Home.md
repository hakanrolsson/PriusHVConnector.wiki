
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

| Name | Connector | Description |
|------|-----------|-------------| 
|NOOD|24C|Converter|
|VLO|31C|Converter| 
|MREL|4C|start Inverter, 12v Converter and IGCT to Battery ECU|
|SPD1|19A|Combination Meter|
|ST2|5A|Power Source Control| 
|RDY|28A|Power Source Control|
|STP|3B|Stop Light (Pedal On)|
|ST1-|2B|Stop Light (Pedal Off)|
|IMI|18A|Transponder Key Computer|
|IMO|26A|Transponder Key Computer|
|IGSW|7A|Ignition|
|EVSW|27A|Ev Switch (Ground)|
|GO|13C|Engine ECU|
|NEO|12C|Engine ECU|
|CANL|9A|Junction Connector|
|CANH|8A|Junction Connector|
|GND1|1A|Body Ground|
|GND2|4A|Body Ground|
|TC|6A|ODB connector|
|BATT|6B|Battery|
|+B2|6C|12v 20A MREL turns on|
|+B1|7C|12v 20A MREL turns on|
|PPOS|10D|Transmission Control ECU|
|CON3|3C|System Main Relay Negative|
|CON2|2C|System Main Relay Positive|
|CON1|1C|System Main Relay Pre Charge|
|EP1|27C|Accel Position Sensor|
|EP2|35C|Accel Position Sensor|
|VPA2|34C|Accel Position Sensor|
|VCP2|33C|Accel Position Sensor|
|VPA1|26C|Accel Position Sensor|
|VCP1|25C|Accel Position Sensor|
|MUU|9B|Inverter|
|MVU|10B|Inverter|
|MWU|11B|Inverter|
|GINV|23B|Inverter|
|MIVT|19B|Inverter|
|MSDN|8B|Inverter|
|MFIV|18B|Inverter|
|OVH|22B|Inverter|
|MIVA|30B|Inverter|
|MIVB|21B|Inverter|
|MIWA|29B|Inverter|
|MIWB|20B|Inverter|
|VH|26B|Inverter|
|GUU|15B|Inverter|
|GVU|14B|Inverter|
|GWU|13B|Inverter|
|GIVT|27B|Inverter|
|GSDN|16B|Inverter|
|GFIV|35B|Inverter|
|GIVA|34B|Inverter|
|GIVB|33B|Inverter|
|GIWA|32B|Inverter|
|GIWB|31B|Inverter|
|OVL|22C|Inverter|
|FCV|20C|Inverter|
|VL|30C|Inverter|
|CPWM|9C|Inverter|
|CSDN|9C|Inverter|
|CT|21C|Inverter|
|GCNV|8C|Inverter|
|ILK|1B|Inverter Interlock Switch|
|GRF|27D|M1|
|GRFG|26D|M1|
|GSN|22D|M1|
|GSNG|21D|M1|
|GCS|23D|M1|
|GCSG|24D|M1|
|MRF|34D|M2|
|MRFG|33D|M2|
|MSN|20D|M2|
|MSNG|19D|M2|
|MCS|32D|M2|
|MCSG|31D|M2|
|MMT|18D|M2|
|MMTG|28D|M2|
|OMT|30D|M2|
|OMTG|29D|M2|
|ASiG|16C|Circuit Breaker Sensor|
|AS1|15C|Circuit Breaker Sensor|
|VSX4|30A|Shift Lever Position Sensor|
|VCX4|31A|Shift Lever Position Sensor|
|VSX3|23A|Shift Lever Position Sensor|
|VCX3|21A|Shift Lever Position Sensor|
|VSX2|24A|Shift Lever Position Sensor|
|E2X2|14A|Shift Lever Position Sensor|
|VCX2|16A|Shift Lever Position Sensor|
|VSX1|25A|Shift Lever Position Sensor|
|E2X1|15A|Shift Lever Position Sensor|
|VCX1|17A|Shift Lever Position Sensor|
|ABFS|20A|Airbag Sensory Assembly|
|P1|17B|Main Switch (Parking Switch)|
|CCS|13A|Combination SW (Cruise Control)|
|WP|5C|AC W/P Relay|
|STB|25B|Inverter (AC)|
|ET1|24B|Inverter (AC)|
|ITE|14C|Inverter (AC)|
|CLK|17C|Inverter (AC)|
|PCON|9D|Transmission Control ECU|

# Links
https://openinverter.org/forum/viewtopic.php?f=14&t=701&start=80

https://openinverter.org/wiki/Toyota_Prius_Gen2_Board

http://www.eaa-phev.org/wiki/Prius_PHEV_TechInfo#CAN_Tools