# Loggbok

Torsdag 16 januari:
Påbörjade med projektplanen samt ett ER-diagram. 

Torsdag 23 januari:
Jag fortsatte med ER-diagrammet och implementerade det i en SQLite3 databas. Den första databasen hanterar användardata med en tabell för användare, grupper och behörigheter.  Kardinaliteten mellan användare och grupper är en-till-många medan kardinaliteten mellan grupper och behörighet är många-till-många. Dessutom började jag skissa på sidan för ett CRUD-gränssnitt för sensorerna. Datan för sensorerna saknar kardinalitet till resten så den kan lika gärna sparas i en separat databas.

Torsdag 30 januari:
Idag har jag skapat app.rb-filen och lagt till statiska rutter som följer "restful routes" för de olika vyerna samt har jag påbörjat på ett inloggningssystem. Jag har även lagt till css. 

Torsdag 6 februari:
Jag har fortsatt på inloggningssystemet och även fixat så att man kan registrera användare. Inloggningssystemet fungerar så att efter en inloggning eller aktivitet på hemsidan är inloggningen endast aktiv i 20 minuter. Sedan behöver man logga in på nytt. Detta på grund av säkerhetsskäl ifall någon lyckas sno din kaka från din kakburk.

Torsdag 20 februari:
Idag har jag främst omstrukturerat min kod för enligt Model–view–controller strukturen och flyttat och skrivit om kod från kontrollern app.rb till modellen model.rb. Dessutom har jag uppdaterat CSS:en och vyerna samt fixat till några fel med inloggningen. Jag har även lagt till möjligheten att logga ut. 

Torsdag 27 februari:
Under dagens lektion har jag fixat så att http-förfrågningar om sensordata och kamerabilder vidarebefordras till LifeTech-servern. För sensordatan fungerar servern som en proxy eftersom webbläsare ofta blockerar XMLHttpRequest från en annan toppdomän (origin). Dessutom har jag lagt till kameravyn, mediavyn samt en 404-sida.

Torsdag 12 mars:
Idag har jag fixat så att man kan ändra sitt lösenord.

Torsdag 19 mars:
Idag har fixat min andra databas för sensorer samt påbörjat ett CRUD-interface. CRUD-gränssnittet är uppbyggt med html-table. Dessutom har jag fixat så att den hämtar grupperna och sensortyperna från databasen.

Torsdag 26 mars:
Jag har fortsatt med CRUD-gränssnittet för sensorer samt påbörjat på behörighetsystemet. Dessutom fick jag feedback på mitt arbete hittills. Varje användare har en tilldelat grupp och vardera grupper har vissa behörigheter. I databasen är det en många-till-många relationen eftersom en grupp kan ha flera behörigheter samt kan en behörighet has av flera grupper. I SQL-förfrågan för om man har behörighet krävdes användningen av inner join för att göra det i en förfrågan.

Torsdag 16 april: 
Idag har jag mestadels lagt till Yard dokumentation för min kod.

Torsdag 23 april:
Idag har jag lagt till administratörsverktyg där man kan ändra behörigheter för olika grupper samt ta bort registrerade användare. Behörighetssystemet använder nu rätt regex i en before-block. Ett problem jag stötte på var att regex i sinatra automatiskt lägger till ^ och $ i början och i slutet vilket var lite förvirrande.