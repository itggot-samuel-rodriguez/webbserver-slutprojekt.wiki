## 2018-03-15
# Vad har jag gjort
Har valt att göra en sida med kontaktlistor. Har börjat kolla på kriterierna och börja skissa på sekvensdiagram med många till många relation. Har börjat göra filer i dokumentet webbserverprogrammering.
# Vad var svårt? / Vad hade jag problem med?
Jag hade svårt för att skissa ihop diagrammen till en början.
# Vad ska jag göra nästa gång?
Nästa gång ska jag börja applicera mina diagram i SQL-databasen och börja koda.

## 2018-03-22
# Vad har jag gjort
Har börjat programmera i app.rb och länka ihop den med index.slim. Har börjat programmera så att man kan logga in och registrera sig på hemsidan och börjat bolla med get och post mellan de olika slim-filerna och app.rb och detta med hjälp av att länka ihop min kod med min sekvenstabell/databas. Har även startat upp en virtuell box.
# Vad var svårt? / Vad hade jag problem med?
Det var svårt att följa de steg som gavs för att ladda ner ett speciellt script till den virtuella boxen eftersom det krävde att man skulle klona olika filer på rätt ställen och sedan starta upp den i kommandoprompten.
# Vad ska jag göra nästa gång?
Nästa gång skall jag fortsätta med log in system och försöka komma in på att koda in registreringen.
## 2018-03-29
# Vad har jag gjort
Har börjat programmera in registreringsfunnktioner. Har länkat ihop min kod med databasen. Har börjat lägga till inputs med användarnamn och lösenord. Har även börjat kryptera in lösenordsfunktionen. Om ett användarnamn redan finns så har jag lagt till en rescue som tvingar användaren att byta användarnamn med hjälp av en output som säger "Username not available". Har även lagt till en funktion där man ska skriva in samma lösenord två gånger, och om de inte matchar så blir outputen "Passwords do not match"..
# Vad var svårt? / Vad hade jag problem med?
Hade problem med att skapa sekvensdiagram då jag glömt av hur de fungerar. 
# Vad ska jag göra nästa gång?
Nästa gång skall jag börja skriva kod som gör det möjligt att skapa kontakter.
## 2018-04-12
# Vad har jag gjort
Har börjat skriva kod som möjliggör att skapa kontakter. Detta gjordes genom att först länka in databasen. Lade till en funktion i samma post där bugfixen fixas, eftersom man av någon anledning kunde skapa kontakter utan att logga in. Om man försöker göra detta så kommer ett message:"You are not logged in". 
# Vad var svårt? / Vad hade jag problem med?
Det tog lång tid att lista ut hur jag skulle lösa problemet med att skapa kontakter utan att vara inloggad.
# Vad ska jag göra nästa gång?
Nästa gång kommer jag att börja skriva kod som möjliggör att radera kontakter, samt kommer jag att lägga till sekvensdiagram och ER-diagram i min projektbeskrivning.

## 2018-04-19
# Vad har jag gjort
Jag har skrivit kod som gör det möjligt att radera befintliga kontakter. Har även skrivit kod som möjliggör att uppdatera kontakter. Koden hämtar uppdaterings-id från routen och om man ändrar på route så kan man inte gå in i andras kontons kontakter och ändra. Den ger en check om du har tillgång till contact innan du kan uppdatera.
# Vad var svårt? / Vad hade jag problem med?
Problemet som uppstod idag var att det inte gick att kryptera in kontakternas lösenord till databasen. Det gick att registrera kontakter men inte att sedan logga in eftersom byebug startades när man tryckte på log in.
# Vad ska jag göra nästa gång?
Nästa gång skall jag föröka lösa klart problemet med inloggningen, sedan fortsätta med nya funktioner som att logga ut och error backup.

## 2018-04-26
# Vad har jag gjort
idag har jag gjort det möjligt att registrera sig och skapa en hasch i databasen till det lösenord man skriver in vid registreringen. Jag har fixat ett problem med bugfix då den stannade upp hemsidan från att logga in.
# Vad var svårt? / Vad hade jag problem med?
satt länge och kunde inte connecta databasen och koden med hemsidan eftersom jag satt i fel dokument.
# Vad ska jag göra nästa gång?
Nästa gång skall jag börja med många till många relation och göra så att man kan logga ut. 

## 2018-05-03
# Vad har jag gjort
Idag har jag skapat en många till många relation i min kod som möjliggör att många användare kan ha många kontakter på min hemsida var funktion alltså är kontaktlista. Jag har även raderat onödig och överflödig kod. Nu är hemsidan klar. Man kan registrera sig som en ny användare, logga in, skapa/lägga till kontakter, radera kontakter och logga ut. Man kan även se felmeddelanden som när man har skrivit in fel inloggning("user does not exist") och när en an användare inte finns att lägga till("username does ont exist"). 
# Vad var svårt? / Vad hade jag problem med?
Det tog lång tid att förstå hur jag skulle skapa en många till många relation, innan det blev som jag ville. Det var efter mycket trial and error de önskade resultaten framställdes.
