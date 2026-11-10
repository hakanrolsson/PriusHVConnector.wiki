# CON1 / CON2 relays

On the Prius the HV control ECU switches the System Main Relays through its CON1 (pre-charge) and CON2 (main positive) outputs. The openinverter board cannot drive these directly, so each one goes through a small 12 V relay on the interface board. CON3 (main negative) is not switched: it is tied to +B2.

| Relay | Prius signal | Prius pin | Coil driven by | Contact |
|-------|--------------|-----------|----------------|---------|
| K1 | CON1 (System Main Relay Pre Charge) | 1C | OI ECU Pin#16 | +B2 to CON1 |
| K2 | CON2 (System Main Relay Positive)   | 2C | OI ECU Pin#15 | +B2 to CON2 |

Both are the **SRA-12VDC-CL** (12 V coil, 1 changeover contact, LCSC C60169, footprint `Samacsys:SRA12VDCCL`).

## Wiring

```
              +B2 (Pin#20, 6C)
                 |
        +--------+--------+
        |      coil       |            K1 shown, K2 identical but on Pin#15
        |    pin 4  pin 1 |
        +--------+--+-----+
                    |
                    +---- Pin#16 on OI ECU  (Pre-Charge Control, ground signal)

  +B2 ----------------- pin 5 (COM)
                         pin 2 (NO)  ---- CON1 terminal (2C/1C on the Prius connector)
                         pin 3 (NC)  ---- not connected
```

| Relay pin | Function | K1 net | K2 net |
|-----------|----------|--------|--------|
| 4 | Coil, +12 V side | +B2 | +B2 |
| 1 | Coil, switched side | CON1_DRV (Pin#16) | CON2_DRV (Pin#15) |
| 5 | Contact common | +B2 | +B2 |
| 2 | Contact normally open | CON1 | CON2 |
| 3 | Contact normally closed | not connected | not connected |

## Coil indicator LEDs

Each relay has a red LED with a 1 kΩ series resistor, the same circuit as on the Zombie relay board. It sits across the coil, so it lights whenever the OI ECU output pulls the coil low and shows that the relay is on.

```
  +B2 ---[ R 1 kΩ ]---[>|  LED ]--- CONx_DRV (OI ECU Pin#16 / #15)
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
2. The relay contact puts +B2 (12 V) on the CON1 / CON2 terminal, which is what the Prius HV ECU would otherwise do. The System Main Relay coils are grounded inside the SMR box (Prius wiring diagram, EWD page 106: CON1/CON2/CON3 go to SMR A1/A2/A3), so 12 V on the terminal energises the coil and the contactor closes. CON3 is simply tied to +B2, so the negative contactor is always on.
3. +B2 (12 V, Pin#20) powers every relay coil, as already noted in the connector table.

CON1 is the pre-charge contactor because it is the one with the pre-charge resistor in its high-voltage path inside the System Main Relay box (Prius wiring diagram, EWD page 106). CON2 closes the main positive path directly.

Order in the car is pre-charge (CON1), then main positive (CON2), with CON3 always tied to +B2. The sequence itself is decided by the OI firmware, not by this board.

## Still to confirm

- Pin#15 is DC (HV) Switch Control and Pin#16 is Pre-Charge Control, both ground signals, so K2 (main positive) is on Pin#15 and K1 (pre-charge) on Pin#16.
- The contact side (+B2 to CONx) follows the Prius wiring diagram, where the SMR coils are grounded in the SMR box and driven with 12 V from the ECU. Confirm CONx really sees no other load on your car's harness.
- No flyback diode is fitted across the relay coils on this board. Check whether the inverter outputs already have one.
