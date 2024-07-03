## Oversigt
* Oprettelse af database
* Tabeller
* Primary keys og foreign keys
* Insert, Select, Update, Delete
* Joins og Views

## Emner
### Oprettelse af database
Vi gennemgik hurtigt hvordan man installere en MSSQL server på en Windows 10 maskine, og hvordan du derefter opretter en ny database både igennem SSMS og en query.

### Tabeller
En tabel skal bruge et navn, og så skal den bruge nogle columns. Et column består af 3 elementer. Først et navn, så en data type, og derefter en constraint. Vores constraint bliver normalt brugt til validering af vores data, som fx ville du gerne sikre dig at et password er 6 tegn eller mere (Fx. ved at bruge ``check (len(COL_NAME) >= 6)``).

En tabel skal også have en primary key.

### Primary keys og foreign keys
En primary key er en unik nøgle som hver eneste record skal have. Den er normalt sat til et ID, men kan blive sat til hvad end du har brug for. 

### Insert, Select, Update, Delete
Her lærte vi om basic CRUD (Create, Read, Update, Delete).  

* **Insert:** Insert bliver brugt til at indsætte en ny record i en tabel  
* **Select:** Select bliver brugt til at hente en eksisterende record fra en tabel  
* **Update:** Update bliver brugt til at ændre på en eksisterende record i en tabel  
* **Delete:** Delete bliver brugt til at fjerne en eksisterende record fra en tabel 

### Joins og views
#### Joins
Join er brugt til at samle columns fra forskellige tabeller. Det kan bruges til et select statement så du kan hente specifik data fra flere tabeller uden at skulle sende flere requests. Et join kan laves ved at først select de columns du ville have fra de forskellige tabeller. Når du har lavet din normalle select statement (men med ekstra columns fra andre tables), skal du join din anden tabel på din første tabel nogenlunde sådan her ``join col2 on col1.col2Id = col2.id``. Her siger du at ``col2`` skal join der hvor ``col2.id`` matcher ``col1.col2Id``. 

Der er 4 forskellige former for joins:  

* **Inner Join:** Begge columns skal matche før den joiner  
* **Left Join:** Kun den højre skal matche, den venstre bliver altid valgt  
* **Right Join:** Kun den vesntre skal matche, den højre bliver altid valgt  
* **Full Outer Join:** Alle der matcher bliver valgt

#### Views
Et view er en virtuel tabel som kan blive queried som en normal tabel.
```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```
Den bliver opdateret hver gang den bliver queried, for at holde dataen up to date. Den er også ofte kombineret med joins hvis man ofte skal hente data fra flere tabeller i en enkelt query.