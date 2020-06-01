# Welcome to the e-vent wiki!

## Description
E-Vent is a library that enables input and control functionality of a Servo DC Motor to manipulate an arm to enable squeezing of an Ambu bag. It is designed for an Ambu bag respirator.

## Hardware Specifications
Here we describe the core specifications of the motor and controller being used
The arm moves upto ~30 degrees

### Motor: Andy Mark AM 3656 188:1
Position range: -100 to 700 clicks
Velocity range: 1800 clicks/s
Acceleration range: 200000 clicks/s^2

### Controller: BasicMicro RoboClaw Solo
reference: [http://downloads.basicmicro.com/docs/roboclaw_user_manual.pdf](Roboclaw User Manual)

### Encoder
Measured in Clicks

### Pneumatic Actuation Range
reference: `Constants.h`
RR: 10 to 35 BPM, @1 steps
IE: 1:1to4, @0.1 steps
Vol: 100 to 800 ml, @25 steps
AC: 2 to 5, @0.1 steps
PEEP Pause: 0.05 to 1.0 sec

### Operation to Pneumatic Calculations
`C`
`void calculateWaveform(){`\
`tPeriod = 60.0 / knobs.bpm();`\
`tHoldIn = tPeriod / (1 + knobs.ie());`\
`tIn = tHoldIn - HOLD_IN_DURATION;`\
`tEx = min(tHoldIn + MAX_EX_DURATION, tPeriod - MIN_PEEP_PAUSE);`\


### Pneumatic Operation Defaults
Homing Volts: 30V
Homing Pause: 1.0 sec
Max Pressure: 40 cmH2O
Min Plateau Pressure: 5 cmH2O
Max Resist Pressure: 2.0
Min Tidal Pressure

### Motor States
`enum States {
DEBUG_STATE,       // 0
IN_STATE,          // 1
HOLD_IN_STATE,     // 2
EX_STATE,          // 3
PEEP_PAUSE_STATE,  // 4
HOLD_EX_STATE,     // 5
PREHOME_STATE,     // 6
HOMING_STATE,      // 7
OFF_STATE          // 8
};`

