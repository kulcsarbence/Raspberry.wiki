Mindezek után már nincs más hátra mint, a GPIO pinek kiosztása. Ezek egy része már szerepelt a kódban (lásd `main.py`).
Más részük pedig a felhasznált library-ben volt definiálva. Sok esetben (pl. GND, 3v, 5v a Raspberry GPIO portjain többször is szerepelnek, ebben az esetben a felhasznált pin, szabod választható.
Ez az `rc-522`-es rfid olvasó esetében:

| Board pin name | Board pin | Physical RPi pin | RPi pin name | 
|----------------|-----------|------------------|--------------|
| SDA            | 1         | 24               | GPIO8, CE0   | 
| SCK            | 2         | 23               | GPIO11, SCKL | 
| MOSI           | 3         | 19               | GPIO10, MOSI | 
| MISO           | 4         | 21               | GPIO9, MISO  |
| IRQ            | 5         | 18               | GPIO24       |
| GND            | 6         | 20               | Ground       |
| RST            | 7         | 22               | GPIO25       |
| 3.3V           | 8         | 17               | 3V3          |

A távolság merő szenzor, a kapu és a ledek esetében a pin kiosztás a `main.py`-ban van definiálva:
```python
trigPin = 35    # szenzor trigger
echoPin = 37    # szenzor echo 
gLedPin = 38    # zöld led pin
rLedPin = 40    # piros led pin
gatePin = 39    # kapu trigger pin
```
Az LCD kijelző pinjei előre definiáltak:

| Board pin name | Board pin | Physical RPi pin |   RPi pin name   | 
|----------------|-----------|------------------|------------------|
| SDA            | 3         | 3                | GPIO2, SDA1, I2C | 
| SCL            | 4         | 5                | GPIO3, SCL1, I2C | 