
Ezt követően definiáljuk a funkciót amely beolvassa számunkra az olvasóhoz érintett kártya UID kódját, ellenőrzi a hibamentes működést majd az így kapott UID kódot vissza adja a hívó számára.
```python
def getUID():
    toReturn = [0 for x in range(5)]
    while True:
        rdr.wait_for_tag()
        (error, tag_type) = rdr.request()
        if not error:
            (error, uid) = rdr.anticoll()
            if not error:
                return uid;
    rdr.cleanup()
    return toReturn
```