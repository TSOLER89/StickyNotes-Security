# Security Reflections

## SQL Injection

Problem: Filtervärdet sattes direkt in i en SQL-sträng.

Attack: Jag använde payloaden `%' OR Author LIKE '%` i filterfältet och kunde se notes som inte tillhörde min användare.

Konsekvens: En angripare kan läsa data från andra användare.

Fix: Jag ersatte `FromSqlRaw` och string interpolation med LINQ, så att Entity Framework bygger en säker query.

Verifiering: Efter fixen returnerade samma payload inte längre andra användares notes.

## Broken Access Control

Problem: API:et kontrollerade att användaren var inloggad, men inte alltid att användaren ägde noten.

Attack: Jag försökte ändra eller ta bort en note med ett `noteId` som tillhörde en annan användare.

Konsekvens: En användare kan ändra eller radera andra användares data.

Fix: Jag lade till en server-side kontroll där `note.Author` jämförs med den inloggade användaren.

Verifiering: Efter fixen fick jag `403 Forbidden` när jag försökte ändra eller ta bort någon annans note.

## Cross Site Scripting

Problem: Klienten använde `innerHTML` för att visa note-innehåll.

Attack: Jag skapade en note med `<svg/onload=alert('XSS')>`.

Konsekvens: En angripare kan få JavaScript att köras i en annan användares webbläsare.

Fix: Jag ändrade `innerHTML` till `innerText`.

Verifiering: Efter fixen visades payloaden som vanlig text och kördes inte.

## Insecure Deserialization

Problem: Json.NET var konfigurerat med `TypeNameHandling.Auto`.

Attack: Jag skickade JSON med `$type` och fick servern att skapa en oväntad klass.

Konsekvens: En angripare kan i värsta fall få servern att köra oönskad kod.

Fix: Jag ändrade till `TypeNameHandling.None`.

Verifiering: Efter fixen skrevs inte längre `Access granted` i terminalen.

## Vulnerable and Outdated Components

Problem: Projektet använde felstavade paket: `Swashbukle.AspNetCore`.

Attack: När sårbarheten aktiverades kunde paketet skriva `VULNERABILITY ENABLED`.

Konsekvens: Ett falskt paket kan innehålla skadlig kod.

Fix: Jag bytte till de riktiga paketen `Swashbuckle.AspNetCore` och `Swashbuckle.AspNetCore.Newtonsoft`.

Verifiering: Projektet byggde med rätt paket och de falska paketen användes inte längre.