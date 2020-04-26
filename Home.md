# Loggbok

Torsdag 16 januari:
Påbörjade med projektplanen samt ett ER-diagram. Webbapplikationen kommer vara en utbyggnad för webbsidan från gymnasiearbetet NTI Lifetech. I nuläget har vi har projektet en hemsida byggd på en självskriven webbserver i C# som kan visa realtidsdata samt kamerabilder. Skillnaden med den versionen kommer här ett inloggningssystem för medlemmar och extra funktionalitet. Det blir mer ett koncept på hur den hemsidan skulle kunna utvecklas.

Torsdag 23 januari:
Jag fortsatte med ER-diagrammet och implementerade det i två SQLite3 databaser. Den första databasen hanterar användardata med en tabell för användare, grupper och behörigheter. Kardinaliteten mellan användare och grupper är en-till-många medan kardinaliteten mellan grupper och behörighet är många-till-många. Dessutom började jag skissa på sidan för ett CRUD-gränssnitt för sensorerna. Datan för sensorerna saknar kardinalitet till resten så den kan lika gärna sparas i en separat databas för att få det mer modulärt.

Torsdag 30 januari:
Idag har jag skapat app.rb-filen och lagt till statiska rutter som följer "restful routes" för de olika vyerna samt har jag påbörjat på ett inloggningssystem. Jag har även lagt till CSS:en från Lifetech servern.

Torsdag 6 februari:
Jag har fortsatt på inloggningssystemet och även fixat så att man kan registrera användare. Inloggningssystemet fungerar så att efter en inloggning eller aktivitet på hemsidan är inloggningen endast aktiv i fem minuter. Sedan behöver man logga in på nytt. Värdet i sektionskakan ändras varje gång en förfrågan där inloggning krävs. Den kollen sker i ett before block med regex för de sidorna som kräver inloggning. Detta på grund av säkerhetsskäl ifall någon lyckas sno din kaka så blir den snabbt helt meningslös.

Torsdag 20 februari:
Idag har jag främst omstrukturerat min kod för enligt Model–view–controller (MVC) strukturen och flyttat och skrivit om kod från kontrollern app.rb till modellen model.rb. Dessutom har jag uppdaterat CSS:en och vyerna samt fixat till några fel med inloggningen. Jag har även lagt till möjligheten att logga ut.

Torsdag 27 februari:
Under dagens lektion har jag fixat så att http-förfrågningar om sensordata och kamerabilder vidarebefordras till LifeTech-servern. För sensordatan fungerar servern som en proxy eftersom webbläsare ofta blockerar XMLHttpRequest från en annan toppdomän (origin). Då förfrågningarna om den datan kan alltså inte sickas direkt till Lifetech-servern utan måste gå via Sinatra servern. Dessutom har jag lagt till kameravyn, mediavyn samt en 404-sida.

Torsdag 12 mars:
Idag har jag fixat så att man kan ändra sitt lösenord. Detta är en viktig funktion för webbapplikationen eftersom någon redan registrerad användare registrerar nya användare.

Torsdag 19 mars:
Idag har fixat min andra databas för sensorer samt påbörjat ett CRUD- gränssnitt. CRUD-gränssnittet är uppbyggt med HTML-table. Dessutom har jag fixat så att den hämtar grupperna och sensortyperna från databasen.

Torsdag 26 mars:
Jag har fortsatt med CRUD-gränssnittet för sensorer samt påbörjat på behörighetsystemet. Dessutom fick jag feedback på mitt arbete hittills. Varje användare har en tilldelat grupp och vardera grupper har vissa behörigheter. I databasen är det en många-till-många relationen eftersom en grupp kan ha flera behörigheter samt kan en behörighet has av flera grupper. I SQL-förfrågan för om man har behörighet krävdes användningen av inner join för att göra det i en förfrågan. För att kollen för behörighet sker i ett before block en regex för de sidor som kräver behörighet.

Torsdag 16 april:
Idag har jag mestadels lagt till Yard dokumentation för min kod.

Torsdag 23 april:
Idag har jag lagt till administratörsverktyg där man kan ändra behörigheter för olika grupper samt ta bort registrerade användare. Behörighetssystemet använder nu rätt regex i en before-block. Ett problem jag stötte på var att regex i Sinatra automatiskt lägger till ^ och $ i början och i slutet vilket var lite förvirrande och var lite svårt att komma på. 

Torsdag 23 april:
Idag har jag lagt till administratörsverktyg där man kan ändra behörigheter för olika grupper samt ta bort registrerade användare. Behörighetssystemet använder nu rätt regex i en before-block. Ett problem jag stötte på var att regex i sinatra automatiskt lägger till ^ och $ i början och i slutet vilket var lite förvirrande.