```sh
avr-gcc -g -O2 -mmcu=atmega328 -o test_wait.elf test_wait.c wait.o
../build/app/simulavr -d atmega328 -f test_wait.elf -T exit
```

|       | `wait1us` | `wait10us` |
|-------|-----------|------------|
| 8Mhz  | 9         | 81         |
| 16Mhz | 17        | 161        |
| 20Mhz | 21        | 201        |

```
#if CPU_FREQ == 20000000
;20MHz: clock cycle 50ns	x = 2

.global wait5us		;wait 5µs
.global wait4us		;wait 4µs
.global wait3us		;wait 3µs
.global wait2us		;wait 2µs
.global wait1us		;wait 1µs

;wait10us
 rcall wait5us		;5µs
;proceed with wait5us	;+5µs

wait5us:
 rcall wait1us		;1µs
;proceed with wait4us	;+4µs

wait4us:
 rcall wait1us		;1µs
;proceed with wait3us	;+3µs

wait3us:
 rcall wait1us		;1µs
;proceed with wait2us	;+2µs

wait2us:
 rcall wait1us		;1µs
;proceed with wait1us	;+1µs

wait1us:
 rcall wait500ns	;500ns
;proceed with wait500ns	;+500ns

wait500ns:
 LGT8FX8P_EXTRA_NOPS
 nop
 nop
 nop                    ;500ns
#endif
```

```
rcall wait5us   ;7 clocks in wait10us
rcall wait1us   ;7 clocks in wait5us
rcall wait1us   ;7 clocks in wait4us
rcall wait1us   ;7 clocks in wait3us
rcall wait1us   ;7 clocks in wait2us
rcall wait500ns ;7 clocks in wait1us
nop$nop$nop     ;3 clocks in wait500ns
nop$nop$nop     ;3 clocks in wait500ns
rcall wait1us   ;7 clocks in wait5us
rcall wait1us   ;7 clocks in wait4us
rcall wait1us   ;7 clocks in wait3us
rcall wait1us   ;7 clocks in wait2us
rcall wait500ns ;7 clocks in wait1us
nop$nop$nop     ;3 clocks in wait500ns
nop$nop$nop     ;3 clocks in wait500ns
rcall wait1us   ;7 clocks in wait4us
rcall wait1us   ;7 clocks in wait3us
rcall wait1us   ;7 clocks in wait2us
rcall wait500ns ;7 clocks in wait1us
nop$nop$nop     ;3 clocks in wait500ns
nop$nop$nop     ;3 clocks in wait500ns
rcall wait1us   ;7 clocks in wait3us
rcall wait1us   ;7 clocks in wait2us
rcall wait500ns ;7 clocks in wait1us
nop$nop$nop     ;3 clocks in wait500ns
nop$nop$nop     ;3 clocks in wait500ns
rcall wait1us   ;7 clocks in wait2us
rcall wait500ns ;7 clocks in wait1us
nop$nop$nop     ;3 clocks in wait500ns
nop$nop$nop     ;3 clocks in wait500ns
rcall wait500ns ;7 clocks in wait1us
nop$nop$nop     ;3 clocks in wait500ns
nop$nop$nop     ;3 clocks in wait500ns
```