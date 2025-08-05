## overview
three registers
- CNF1
- CNF2
- CNF3

## registers

- CNF1.SJW<6.2> Synchronization Jump Width Length
- CNF1.BRP<5,6> Baud Rate Prescaler

- CNF2.BTLMODE<7,1> PS2 bit time length
- CNF2.SAM<6,1> Sample point configuration
- CNF2.PHSEG1<3, 3> PS1 length
- CNF2.PRSEG2<2, 1> Propagation segment length
- CNF2.PRSEG1<1,1>
- CNF2.PRSEG0<0,0>

> Not clear why SJWn, BRPn, PRSEGn, etc

- CNF3.SOF<7,1> Start of frame signal
- CNF3.WAKFIL<6,1> Wake-up filter
- CNF3.PHSEG2<0,3> PS2 length

## actual
``CNF1 = 0x40``
- synchronizationJumpWidthLength = 0
- baudRatePrescalar = 0x40=64

``CNF2 = 0xF6 // 0b11110110``
- PS2 bit time length = 1
- samplePointConfiguration = 1
- ps1Length = 6
- Propagation segment length = 6

``CNF3 = 0x84 // 0b10000100``
- startOfFrame = 1
- wakeUpFilter = 0
- ps2Length = 4



