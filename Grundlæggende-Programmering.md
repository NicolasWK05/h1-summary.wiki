## Oversigt
* Data typer
* Collections
* Loops

## Emner
### Data type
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

### Collection
#### Array
Arrays er den mest basale form for collection. I en array har en fast størrelse og data type. Du kan finde ting i en array ved at refererer til index i den array. Arrays har et mindre resourceforbrug end de andre. For at forstørre en array, skal du først lave en ny array med den nye størrelse, og derefter skal clone de gamle værdier over i den nye array. Efter det smider dotnet runtimen selv arrayen ud.
#### List
Lister er næsten det samme som Arrays, men dotnet runtimen tager sig af nogen ting for dig. En liste har en dynamisk størrelse, dvs at du ikke behøves selv at gå igennem processen for at forstørre en array, det gør den for dig. En liste har også nogle flere metoder bygget ind i klassen.
#### Map
Et map (ofte kaldet hash map eller key map) er collection der i stedet for et index, bruger hvad en unik "key". Det er somregelt en string som refererer til et index i en array. Så selv hvis ting bliver rykket rundt i arrayet, ville du altid kunne finde det du leder efter. Fx. kan du opbevare noget bruger data i et map, og så have deres ID som key, på den måde kan du altid lynhurtigt hente din data uden er tænke på om den stadig ligger samme sted i din array.

#### Dictionary
En dictionary er det samme for et map som List er for Array. En dictionary har dynamisk størrelse og nogen "nice to have" metoder bygget ind.

### If/Else og Switch Case
#### If
If statements er noget af det mest basic programmering. De har 2 komponenter, en condition og en body. Dens body er it stykke kode som den kører hvis dens condition er sand (true).

#### Else
Et else statement har kun et komponent. Den skal bruge en body (code block), som den kører. Den kræver et gyldigt if statement før else statementet, og kører kun hvis if statementet ikke kører (condition er false)

#### Switch Case
En swtich case er 

### Loops
#### While loop + Do while loop
Et while loop er et simpelt loop som kun tager en "condition". Den condition skal enten return true eller false. Hvis din condition er false når du kommer til loopet, så kører loopet bare ikke, og hvis den ændre sig til false midt i loopet, så færdiggøre den den iteration af loopet før den stopper.

Do while er det samme, men den kører altid en gang før den checker din condition.

#### For loop
Et for loop er tæt på et while loop. Den tager 3 parameter:
* En int variabel som den kan bruge som index (normalt defineret i for() funktionen)
* En condition some skal retunere true eller false, normalt ved hjælp af vores index (ligesom med while loops)
* Et stykke kode den skal køre når du afslutter en iteration, normalt et increment af vores index (Fx. index++)