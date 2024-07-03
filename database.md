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