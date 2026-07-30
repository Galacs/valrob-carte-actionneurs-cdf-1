# Carte actionneurs CDF 1

15 channels 5V 10A servo control can node

## IC List

- ESP32-S3FH4R2 (Main MCU)
- LDL212 (MCU 3v3 LDO)
- SN65HVD (CAN transceiver)
- 2x TPS259472 (5A efuse)

## Top preview

<img width="908" height="906" alt="image" src="https://github.com/user-attachments/assets/eb2161ce-a76b-4e30-9cbc-f055c6b3c80e" />

## Preview 3d render

<img width="855" height="790" alt="image" src="https://github.com/user-attachments/assets/56e42a1c-b1ad-4609-a388-8e98b002c223" />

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
