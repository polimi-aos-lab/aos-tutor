# 2. Embedded and micro-controller programming

Deck: 20260113a (`20260113a.pdf`), pages 4-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 4: 1.4. General question (points 2)

![page 4](pages/p004.jpg)

````text
1.4. General question (points 2)
What is a biovec structure?

Solution. See lecture notes.

2. Embedded and micro-controller programming
2.1. Passive sensor (points 7)
You are writing the device driver for a PIR (passive infrared) movement sensor in an alarm system based on the Miosix OS. The peripheral
has a single register:
PIR_CFG: Address: 0xC0012000, Initial value upon reset: 0x00
                                             7     6     5     4     3     2     1     0
                                          ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
                                          │ U │ U │ U │ U │FLAG │IRQEN│ EN │ U │
                                          └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
                                             U     U     U     U   rc_w1 rw     rw     U

where bits are specified as:
⋅ EN peripheral enable bit. Writing 1 turns on the peripheral, writing 0 turns it off. For the first 60 seconds after EN is enabled, the PIR is
  initializing and may set FLAG spuriously, possibly triggering spurious interrupts if IRQEN is also set,
⋅ IRQEN interrupt enable bit. Writing 1 causes the interrupt PIR_IRQn to occur whenever FLAG is set,
⋅ FLAG interrupt flag. This bit is set by hardware whenever movement is detected, and must be cleared in software. If the interrupt service
  routine is enabled, the bit must be cleared before the ISR returns,
and bit access modes are:
⋅ U = undefined, writing has no effect, reading returns zero,
⋅ rw = software reading and writing is allowed,
⋅ rc_w1 = bit can be read, writing 0 has no effect, writing 1 clears the bit.
You are required to complete a register definition structure PIR_Struct and a pirInit() initialisation routine (where the > marker is shown)
so that:
⋅ the peripheral is setup so that it will become capable of detecting movements (the initialization function must return immediately, no
  sleeping is allowed here)
⋅ the system is set up so that whenever movement is detected, a given function signalAlarm() is called. The signalAlarm function must
  however not be called during the first 60 seconds since the EN bit is set to avoid triggering alarms spuriously.
Assume to poll the FLAG bit every 500ms using a kernel thread (which in Miosix can be spawned using the standard C++ API).

Solution.

struct PIR_Struct {
    volatile unsigned char CFG;
};

#define PIR       ((struct PIR_Struct*)0xc0012000)
#define CFG_EN    (1 << 1)
#define CFG_FLAG (1 << 3)
#define CFG_IRQEN (1 << 2)

void pirInit() {
    thread t([]{
        PIR->CFG=CFG_EN
        this_thread::sleep_for(60s);
        PIR->CFG |= CFG_FLAG; //Clear FLAG in case it was set spuriously
        for(;;) {
            this_thread::sleep_for(500ms);
            if(PIR->CFG & CFG_FLAG) {
                  PIR->CFG |= CFG_FLAG; //Clear FLAG
                 signalAlarm();
            }
        }
    });

     t.detach();
}
````
