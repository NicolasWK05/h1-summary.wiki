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
En tabel skal bruge et navn, og så skal den bruge nogle fields. Et field består af 3 elementer. Først et navn, så en data type, og derefter en constraint. Vores constraint bliver normalt brugt til validering af vores data, som fx ville du gerne sikre dig at et password er 6 tegn eller mere (Fx. ved at bruge ``check (len(COL_NAME) >= 6)``).

En tabel skal også have en primary key.

### Primary keys og foreign keys
En primary key er en unik nøgle som hver eneste record skal have. Den er normalt sat til et ID, men kan blive sat til hvad end du har brug for. 

### Insert, Select, Update, Delete
Her lærte vi om basic CRUD (Create, Read, Update, Delete).  

**Insert:** Insert bliver brugt til at indsætte en ny record i en tabel  
**Select:** Select bliver brugt til at hente en eksisterende record fra en tabel  
**Update:** Update bliver brugt til at ændre på en eksisterende record i en tabel  
**Delete:** Delete bliver brugt til at fjerne en eksisterende record fra en tabel  