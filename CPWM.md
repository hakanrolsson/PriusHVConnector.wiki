# CPWM (converter PWM)

Back to [[Home]]

CPWM (Prius connector pin 10C) is the converter control signal from the HV control ECU to the DC/DC converter in the inverter assembly (Prius wiring diagram, EWD page 109: HV ECU 10C to converter CPWM on inverter connector pin 13). On the openinverter board it is Pin#31.

| Signal | Prius pin | Connected to |
|--------|-----------|--------------|
| CPWM | 10C | OI ECU Pin#31 |

On a 1.4 board connect CPWM directly to Pin#31. No resistor is needed, the board already has the 12 V pull-up. On older boards add a 470 Ω resistor from the CPWM line to 12 V (Pin#20, +B2).

## Older boards

```
  +B2 (Pin#20, 6C)
     |
   [ 470 Ω ]
     |
     +------------ CPWM terminal (10C on the Prius connector)
     |
     +------------ Pin#31 on OI ECU
```

## How it works

The openinverter page describes the 470 Ω resistor to 12 V as what enables the converter (buck/boost, DC/DC or charge mode). Pin#31 is the board's CPWM connection, so it shares the line with the pull-up.

## Prius Gen2 board version 1.1

On a 1.1 board the CPWM output (Pin#31, X1 P2.11) is not driven by the processor. Version 1.3 has this built in, so a 1.1 board needs two wire links to match it (see the openinverter forum thread https://openinverter.org/forum/viewtopic.php?t=4545):

| Link | From | To |
|------|------|----|
| 1 | STM32F103RBT6 pin 62 (PB9 / TIM4_CH4) | ULN2003AD (IC6) pin 3, input 3B |
| 2 | ULN2003AD pin 14 (output 3C) | P2.11 on X1.2 / ULN2003AD pin 13 (output 4C) |

```
  STM32F103RBT6 pin 62 (PB9/TIM4_CH4) ---- ULN2003AD pin 3  (input 3B)

  ULN2003AD pin 14 (3C) ----+---- X1.2 P2.11 (Pin#31, CPWM)
  ULN2003AD pin 13 (4C) ----+
```

Version 1.3 already has the same connections on the board: the net from IC1 pin 62 to IC6 pin 3, and IC6 pins 13 and 14 joined to X1 P2.11 together with the 12 V pull-up resistor R57.

## Charging with CPWM and CSDN

To start charging the HV battery, CPWM and CSDN are both pulled up to 12 V through a 470 Ω resistor. With CSDN also tied to the DC switch signal (Pin#15), it is pulled low when the pre-charge is complete. See [[CSDN]].
