# Software Setup

## 1. Open Edge Gateway

## 2. IQRF Gateway Daemon

## 3. Gateway Manager

## 4. Gateway Dashboard

# Hardware setup

## 1. [LED strips HW setup](https://github.com/logimic/gateway-dashboard/wiki/LED-strip-hardware-setup)

# Scenarios

## Distinguish my family scenario - **script0.js** (default)
- If the system detects no face the light is off.
- If the system detects female face it switch light to the red.
- If the system detects male face it switch light to the blue.
- If the system detects more people it switch light to green.

## Turn light scenario - **script1.js**
- If the system detects no face the light is off.
- If the system detects any face it switches on green light.


- **script2.js**
  - no face - no light
  - any face above ore equal age 23 - no light
  - any face bellow age 23 - green
- **script3.js**
  - all colours on regardless faces
- **script4.js**
  - all colours off regardless faces
