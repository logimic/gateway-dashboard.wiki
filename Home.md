# Software Setup

## 1. Open Edge Gateway

## 2. IQRF Gateway Daemon

## 3. Gateway Manager

## 4. Gateway Dashboard

# Hardware setup

## 1. [LED strips HW setup](https://github.com/logimic/gateway-dashboard/wiki/LED-strip-hardware-setup)

# Scenarios

Scipts:
- **script0.js** (default)
  - no face - no light
  - face1 male - blue
  - face1 female - red
  - more faces - green
- **script1.js**
  - no face - no light
  - any face - green
- **script2.js**
  - no face - no light
  - any face above ore equal age 23 - no light
  - any face bellow age 23 - green
- **script3.js**
  - all colours on regardless faces
- **script4.js**
  - all colours off regardless faces
