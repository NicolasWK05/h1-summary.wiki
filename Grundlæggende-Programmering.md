## Oversigt
* typer
* variabler
* objecter
* arrays

## Emner
### Typer
Vi gennemgik nogen af de mest brugte data typer, som fx. string, int, bool, byte (ikke brugt særlig ofte??)

#### String
En string er en collection af chars. Chars bliver opbevaret i en buffer, som dotnet runtimen udvider som der bliver skrevet til den. Den udvider bufferen ved at clone bufferen ind i en større buffer når man kommer tæt på at overflow.

#### Int
Int typen er en 32 bit signed integer. Dvs den kan maks fylde 32 bit eller være et helt nummer fra -2147483648 til 2147483647.  
Vær opmærksom på at en integer skal være et helt tal.

#### Bool
En bool kan kun være true eller false. Selvom den kunne nøjes med at fylde en bit (representeret som 0=false og 1=true), så fylder den 1 byte (8 bits), da de fleste PC arkitekturer ikke åbner for manipulation af enkelte bits.

#### Byte
Byte bliver brugt til at opbevarre mindre numre for hukommelse har en betydning. Den fylder kun 1 byte (8 bit), og kan derfor kun indeholder integers imellem 0 og 255.

### Variabler
TBC.
