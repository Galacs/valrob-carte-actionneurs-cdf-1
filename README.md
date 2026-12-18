# Carte actionneurs CDF 1

*2026-02-17 - 2026-04-12*

15 channels 5V 10A servo control can node

## IC List

- ESP32-S3FH4R2 (Main MCU)
- LDL212 (MCU 3v3 LDO)
- SN65HVD (CAN transceiver)
- 2x TPS259472 (5A efuse)

## Related repositories

- [Valrobotik/actionneurs-fw-2026](https://github.com/Valrobotik/actionneurs-fw-2026) (firmware for this board)
- [Galacs/valrob-carte-alim-cdf-1](https://github.com/Galacs/valrob-carte-alim-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-carte-ihm-cdf-1](https://github.com/Galacs/valrob-carte-ihm-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-carte-moteur-cdf-1](https://github.com/Galacs/valrob-carte-moteur-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-pami-cdf-1](https://github.com/Galacs/valrob-pami-cdf-1) (related 2026 CDF board)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

## Pictures

## Pin definitions

```c
#define SERVO_1_PIN 14
#define SERVO_2_PIN 13
#define SERVO_3_PIN 12
#define SERVO_4_PIN 11
#define SERVO_5_PIN 10
#define SERVO_6_PIN 9
#define SERVO_7_PIN 8
#define SERVO_8_PIN 7
#define SERVO_9_PIN 6
#define SERVO_10_PIN 5
#define SERVO_11_PIN 4
#define SERVO_12_PIN 3
#define SERVO_13_PIN 2
#define SERVO_14_PIN 1

#define RGB_PIN 21

#define CAN_TX_PIN 45
#define CAN_RX_PIN 42

#define ILM_A_PIN 17
#define PG_A_PIN 18
#define ILM_B_PIN 15
#define PG_B_PIN 16
```
