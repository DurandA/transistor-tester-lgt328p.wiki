```sh
avr-gcc -g -O2 -mmcu=atmega328 -o test_wait.elf test_wait.c wait.o
../build/app/simulavr -d atmega328 -f test_wait.elf -T exit
```

|       | `wait1us` | `wait10us` |
|-------|-----------|------------|
| 8Mhz  | 9         | 81         |
| 16Mhz | 17        | 161        |
| 20Mhz | 21        | 201        |