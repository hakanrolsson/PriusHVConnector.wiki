# CSDN (converter shutdown)

Back to [[Home]]

CSDN (Prius connector pin 9C) is the signal the HV control ECU sends to the DC/DC converter in the inverter assembly (Prius wiring diagram, EWD page 109: HV ECU 9C to converter CSDN on inverter connector pin 29).

| Signal | Prius pin | Connected to |
|--------|-----------|--------------|
| CSDN | 9C | OI ECU Pin#32 |

## Prius Gen2 board version 1.4

The 1.4 board makes CSDN itself, so connect CSDN directly to Pin#32 (X1 P2.12). No resistor is needed. In the Prius Gen2 schematic:

- Pin#32 is output 1C (pin 16) of the ULN2003 (IC6), with a pull-up resistor (R58) to +12 V.
- The ULN2003 input for it (IC6 pin 1) is PC13, the same processor signal that drives the DC switch output (Pin#15).

So CSDN is 12 V while the DC switch is off and 0 V while it is on. Pin#32 is CSDN on these boards, not `GINV`; GINV goes to ground (GND2) instead.

## Older boards

Boards without the Pin#32 output can get the same behaviour from the DC switch output. Connect CSDN to Pin#15 (DC (HV) Switch Control, ground signal) and, through a 470 Ω resistor, to Pin#20 (+B2):

```
  +B2 (Pin#20, 6C)
     |
   [ 470 Ω ]
     |
     +------------ CSDN terminal (9C on the Prius connector)
     |
     +------------ Pin#15 on OI ECU
```

Pin#15 also drives the main contactor relay K2 (CON2), see [[CON1-CON2-relays]]. The resistor adds about 25 mA to that output when it is pulled low (12 V / 470 Ω).
