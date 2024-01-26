# Javascript

### Funktioner på sidan som använder script:

* Posta inlägg som dyker upp i en feed.
* Användarnamnet sparas via cookies och finns kvar när du besöker sidan nästa gång. Du kan ändra användarnamn när som helst. 
* Ljudeffekt när ett inlägg blir postat.  
* Gilla ett separat inlägg i feed och se det totala antalet gillningar inlägget mottagit.
* Radera inlägg från feed.
* Ändra innehållet i ett postat inlägg genom att klicka på texten.
* Möjlighet att direkt återvända till början av sidan efter att man scrollat ner.
* Ett randomiserat inlägg highlightas.
* Meddelanden äldre än 3 dagar visas inte.
* Errormeddelanden om hämta/skriva till databasen går fel

# Firebase

### Funktioner i databasen:

* Nya inlägg sparas med ett unikt id i databasen.
* Tidpunkten för postandet registreras och placeras i kronologisk ordning.
* Det registreras utifrån användarnamn vem som postat inlägget.
* Antalet gillningar inlägget mottagit registreras.
* När ett inlägg raderas från sidan raderas det även från databasen. 

# Övrigt
* Teckenbegränsning - max 600 tecken, och minst 2 tecken för att skicka (för att undvika att någon råkar skicka tomma meddelanden)
  