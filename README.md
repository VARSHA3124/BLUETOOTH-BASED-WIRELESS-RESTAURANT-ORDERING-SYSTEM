# BLUETOOTH-BASED-WIRELESS-RESTAURANT-ORDERING-SYSTEM
An embedded systems project using the LPC2129 ARM7 microcontroller, HC-05 Bluetooth module, 4×4 keypad, and 16×2 LCD to enable wireless restaurant ordering and real-time order status updates using UART communication and Embedded C.

# Bluetooth-Based Wireless Restaurant Ordering System

## 1. Abstract

The Bluetooth-Based Wireless Restaurant Ordering System is an embedded systems project designed to simplify the food ordering process in restaurants.

This project uses an LPC2129 ARM7 microcontroller, a 4×4 keypad, a 16×2 LCD display, an HC-05 Bluetooth module, and an LED indicator.

The customer can select a table number and food item using the keypad. After confirming the order, the order details are transmitted to a mobile phone through Bluetooth. The restaurant staff can update the order status using a Bluetooth Serial Terminal application. When the order is ready, the LED turns ON and the LCD displays the order status. After dispatching the order, the LED turns OFF and the system becomes ready for the next order.

This project demonstrates the application of embedded C programming, UART communication, GPIO interfacing, and peripheral interfacing in a restaurant automation system.

## 2. Project Description

The main objective of this project is to develop a wireless restaurant ordering system using the LPC2129 microcontroller.

The system allows customers to select their table number and food items through a 4×4 matrix keypad.

The selected information is displayed on a 16×2 LCD. After order confirmation, the microcontroller sends the order details to a mobile phone using the HC-05 Bluetooth module through UART communication.

The restaurant staff can send status commands from the Bluetooth Serial Terminal application.

The system supports two status commands:

- **READY:** Indicates that the food is prepared. The LED turns ON, and the LCD displays "ORDER READY".
- **DISPATCHED:** Indicates that the order has been dispatched. The LED turns OFF, and the system accepts the next order.

The project uses a simple state-based approach to manage table selection, food selection, order confirmation, and order status reception.

## 3. Components Required

### Hardware Components

| S.No | Component                          | Quantity    |
| ---- | ---------------------------------- | ----------- |
| 1    | LPC2129 ARM7 Microcontroller Board | 1           |
| 2    | HC-05 Bluetooth Module             | 1           |
| 3    | 16×2 LCD Display                   | 1           |
| 4    | 4×4 Matrix Keypad                  | 1           |
| 5    | LED                                | 1           |
| 6    | Resistor (330Ω, suitable for LED)  | 1           |
| 7    | 10K Potentiometer (LCD contrast)   | 1           |
| 8    | Connecting Wires                   | As required |
| 9    | Power Supply                       | 1           |
| 10   | Breadboard / Development Board     | 1           |

### Software Requirements

- Embedded C Programming
- Keil µVision IDE
- LPC2129 Device Support Package
- Bluetooth Serial Terminal Mobile Application

## 4. Block Diagram

The main blocks of the project are:

1. LPC2129 Microcontroller
2. HC-05 Bluetooth Module
3. 16×2 LCD Display
4. 4×4 Matrix Keypad
5. LED Indicator
6. Mobile Phone with Bluetooth Serial Terminal Application

## 5. Pin Connections

| Peripheral      | LPC2129 Pin      |
| --------------- | ---------------- |
| LCD RS          | P0.12            |
| LCD EN          | P0.13            |
| LCD D4          | P0.14            |
| LCD D5          | P0.15            |
| LCD D6          | P0.16            |
| LCD D7          | P0.17            |
| LED             | P0.20            |
| Keypad Row 1    | P1.16            |
| Keypad Row 2    | P1.17            |
| Keypad Row 3    | P1.18            |
| Keypad Row 4    | P1.19            |
| Keypad Column 1 | P1.20            |
| Keypad Column 2 | P1.21            |
| Keypad Column 3 | P1.22            |
| Keypad Column 4 | P1.23            |
| Bluetooth TXD   | P0.1 (UART0 RXD) |
| Bluetooth RXD   | P0.0 (UART0 TXD) |

**Note:** Bluetooth TXD and RXD connections are crossed. Ensure voltage compatibility with the LPC2129's 3.3V GPIO pins. The keypad column inputs require suitable pull-ups.

## 6. Working Principle

The project works through the following steps:

**Step 1: System Initialization**

The LCD, UART0, keypad, and LED are initialized.

**Step 2: Table Selection**

The customer selects a table number between 1 and 4 using the keypad.

**Step 3: Food Selection**

The available food items are displayed on the LCD.

| Key | Food Item |
| --- | --------- |
| A   | Biriyani  |
| B   | Curd Rice |
| C   | Dosa      |
| D   | Idly      |

**Step 4: Order Confirmation**

The selected table number and food item are displayed on the LCD. The customer presses the '#' key to confirm the order or '\*' to cancel it.

**Step 5: Bluetooth Communication**

The confirmed order details are transmitted to the mobile phone through the HC-05 Bluetooth module using UART communication.

**Step 6: Order Status Update**

The restaurant staff sends commands through the Bluetooth Serial Terminal application.

- READY – LED ON and LCD displays ORDER READY.
- DISPATCHED – LED OFF and LCD displays ORDER DISPATCHED.

**Step 7: New Order**



After receiving the DISPATCHED command, the system resets the order selection and becomes ready to accept the next order.

## 7. Bluetooth Serial Terminal Commands

The Bluetooth Serial Terminal application is used to send order status commands.

| Command    | Function                                     |
| ---------- | -------------------------------------------- |
| READY      | Indicates that the food is ready             |
| DISPATCHED | Indicates that the order has been dispatched |

**UART Configuration:**

- Baud Rate: 9600
- Data Bits: 8
- Stop Bits: 1
- Parity: None

## 8. Applications

- Restaurant order management
- Wireless food ordering
- Basic restaurant automation
- Embedded system communication applications

## 9. Future Enhancements

- Integration of online payment systems.
- Development of a dedicated mobile application.
- Addition of more tables and food items.
- Integration of a database for storing order details.
- Development of a web-based restaurant management system.

## 10. Conclusion

The Bluetooth-Based Wireless Restaurant Ordering System demonstrates how embedded systems can be used to simplify restaurant operations.

By integrating the LPC2129 microcontroller, keypad, LCD, and Bluetooth communication, the project provides a simple wireless method for placing orders and updating order status.

This project provides practical knowledge of ARM7 microcontrollers, Embedded C programming, UART communication, and hardware interfacing.



idhukku repository name and description la enna kudukalam
