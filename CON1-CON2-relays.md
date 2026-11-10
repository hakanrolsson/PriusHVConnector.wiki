# CON1 / CON2 relays

On the Prius the HV control ECU switches the System Main Relays through its CON1 (pre-charge) and CON2 (main positive) outputs. The openinverter board cannot drive these directly, so each one goes through a small 12 V relay on the interface board. CON3 (main negative) is not switched: it is tied to +B2.

| Relay | Prius signal | Prius pin | Coil driven by | Contact |
|-------|--------------|-----------|----------------|---------|
| K1 | CON1 (System Main Relay Pre Charge) | 1C | OI ECU Pin#15 | GND2 to CON1 |
| K2 | CON2 (System Main Relay Positive)   | 2C | OI ECU Pin#16 | GND2 to CON2 |

Both are the **SRA-12VDC-CL** (12 V coil, 1 changeover contact, LCSC C60169, footprint `Samacsys:SRA12VDCCL`).

## Wiring

```
              +B2 (Pin#20, 6C)
                 |
        +--------+--------+
        |      coil       |            K1 shown, K2 identical
        |    pin 4  pin 1 |
        +--------+--+-----+
                    |
                    +---- Pin#15 on OI ECU  (low side driver, pulls to GND)

  GND2 (Pin#19, 4A) ---- pin 5 (COM)
                         pin 2 (NO)  ---- CON1 terminal (2C/1C on the Prius connector)
                         pin 3 (NC)  ---- not connected
```

| Relay pin | Function | K1 net | K2 net |
|-----------|----------|--------|--------|
| 4 | Coil, +12 V side | +B2 | +B2 |
| 1 | Coil, switched side | CON1_DRV (Pin#15) | CON2_DRV (Pin#16) |
| 5 | Contact common | GND2 | GND2 |
| 2 | Contact normally open | CON1 | CON2 |
| 3 | Contact normally closed | not connected | not connected |

## Coil indicator LEDs

Each relay has a red LED with a 1 kΩ series resistor, the same circuit as on the Zombie relay board. It sits across the coil, so it lights whenever the OI ECU output pulls the coil low and shows that the relay is on.

```
  +B2 ---[ R 1 kΩ ]---[>|  LED ]--- CONx_DRV (OI ECU Pin#15 / #16)
   |                                    |
   +--------------[ relay coil ]--------+
```

| Part | For | Value | Footprint | Nets |
|------|-----|-------|-----------|------|
| R901 | K1 | 1 kΩ | R_0805_2012Metric | +B2 to K1_LED |
| D901 | K1 | LED RED | LED_0805_2012Metric | K1_LED (anode) to CON1_DRV (cathode) |
| R902 | K2 | 1 kΩ | R_0805_2012Metric | +B2 to K2_LED |
| D902 | K2 | LED RED | LED_0805_2012Metric | K2_LED (anode) to CON2_DRV (cathode) |

At 12 V with a typical red LED (about 2 V drop) the indicator draws roughly 10 mA, in parallel with the coil (about 50 mA).

## How it works

1. The OI ECU output (an N-channel MOSFET to GND) pulls the relay coil to ground, which turns the relay on.
2. The relay contact connects the CON1 / CON2 terminal to GND2, which is what the Prius HV ECU would otherwise do. The car's contactor coil is powered and the contactor closes.
3. +B2 (12 V, Pin#20) powers every relay coil, as already noted in the connector table.

Order in the car is pre-charge (CON1), then main positive (CON2), with CON3 always tied to +B2. The sequence itself is decided by the OI firmware, not by this board.

## Still to confirm

- In the inverter schematic connector pin 15 is `OUT_DCSW` and pin 16 is `OUT_PRE`, which is the opposite of the names above. The table follows the pin numbers in this wiki. Check the firmware output mapping before the first power-up.
- The contact side (GND2 to CONx) assumes the contactor coils are ground-switched by the ECU. Verify against the Prius wiring diagram.
- No flyback diode is fitted across the relay coils on this board. Check whether the inverter outputs already have one.
