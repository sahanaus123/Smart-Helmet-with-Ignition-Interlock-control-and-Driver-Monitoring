# System Architecture

## Overview

The system is designed using sensor interfacing,
microcontroller processing, wireless communication,
and ignition control.

## Main Functional Blocks

1. Sensor Input Unit
2. Microcontroller Processing Unit
3. Wireless Communication Unit
4. Receiver and Control Unit
5. Ignition Interlock Unit

## Sensor Input Unit

- IR Sensor: Detects helmet wearing condition.
- MQ-3 Sensor: Detects alcohol presence.
- Eye-Blink Sensor: Monitors eye-blink activity.

## Processing Unit

The microcontroller receives sensor inputs
and processes the information according
to the programmed safety conditions.

## Communication Unit

The RF communication module transfers
relevant information between the transmitter
and receiver sections.

## Control Unit

The receiver processes the received information
and operates the relay-based ignition control
mechanism.

## Overall Architecture

Sensor Inputs
      |
      v
Microcontroller
      |
      v
RF Communication
      |
      v
Receiver Unit
      |
      v
Ignition Control
      |
      v
Vehicle / Prototype Motor
