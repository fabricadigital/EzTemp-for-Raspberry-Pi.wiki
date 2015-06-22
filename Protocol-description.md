## UART Configuration

* Data rate: 9600 bps
* Data bits: 8 bits
* Parity: None
* Stop bits: 1
* Flow control: None

## Packet description

EzTemp responds to 1-byte ASCII commands.
Response contains the command echo, payload (if applicable) and checksum for data integrity.

CMD | PAYLOAD MSB | ... | PAYLOAD LSB | CHECKSUM

After successfully receiving a command, the device responds with the same byte of the command. If response carries nay data, it is sent most significant byte first. The last byte is the checksum.
Checksum is calculated subtracting the precedent bytes to 0xFF.

## Commands

Below are the available commands and their responses. Examples are at 25 C (77 F), 50% RH and 1023 ADC counts out of 2047 for the external signal.

### Command 'c'

Get temperature in Celsius degrees.

Response:
0x63 ('c') | 0x19 (25d) | 0x83

### Command 'd'

Get temperature in Celsius degrees with 0.1 C resolution. Returns temperature multiplied by 10.

Response:
0x64 ('d') | 0x00 (0d) | 0xFA (250d) | 0x05

### Command 'f'

Get temperature in Fahrenheit.

Response:
0x66 ('f') | 0x4D (77d) | 0x4C

### Command 'g'

Get temperature in Fahrenheit with 0.1 F resolution. Returns temperature multiplied by 10.

Response:
0x67 ('g') | 0x03 | 0x02 (0x0302 = 770d) | 0x8E

### Command 'h'

Get relative humidity with 1% resolution.

0x68 ('h') | 0x32 (50d) | 0x65

### Command 'i'

Get relative humidity with 0.1 % resolution. Returns relative humidity multiplied by 10.

Response:
0x69 ('i') | 0x01 | 0xF4 (0x01F4 = 500d) | 0xA1

### Command 'x'

Get ADC counts for external signal. Maximum ADC counts is 2047, so signal voltage is: counts * 3.3V / 2047.

Response:
0x78 ('x') | 0x03 | 0xFF ( 0x03FF = 1023d) | 0xE4