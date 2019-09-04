This page is intended to help in understanding the connection of the CC3200 with the ultrasonic sensor HC-SR04.

### Intrduction

A good start is to see the [PINMUX](https://github.com/sal0w/CC3200-Ultrasonic-sensor-HC-Sr04/blob/salow/pinmux.c) So use the following pins to connect with the ultrasonic sensor HC-SR04.

PIN64 with Trigger Pulse Input of HC-SR04

PIN_08 with Echo Pulse Output of HC-SR04

5V of CC3200 with 5V Supply 

GND of CC3200 with 0V Ground 

[Circuit Diagram]

### Explanation

As you can see from [Datasheet of HC Sr04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) The trigger pulse has to be sent at 10us high-level signal this is done by

```C
MAP_GPIOPinWrite(GPIOA1_BASE, PIN_64,PIN_64);
UtilsDelay(266);
MAP_GPIOPinWrite(GPIOA1_BASE, PIN_64, ~PIN_64);
```

The Module automatically sends eight 40 kHz and detect whether there is a pulse signal back. 
IF the signal back, through high level, time of high output IO duration is
the time from sending ultrasonic to returning.
Test distance = (high level time×velocity of sound (340M/S) / 2

```C
if (GPIOPinRead(GPIOA2_BASE,PIN_08) == 2){
    HWREG(TIMERA2_BASE + TIMER_O_TAV ) = 0; //Loads value 0 into the timer.
    long ad = MAP_TimerLoadGet(TIMERA2_BASE,TIMER_A);
    TimerEnable(TIMERA2_BASE,TIMER_A);
    echowait=1;
}
```
