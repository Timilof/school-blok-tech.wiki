### Setup

first step is Zeit installeren 

```
npm i -g now
```
- tweede stap is het inloggen bij Zeit
- de derde stap is het zetten van je environment variables  
dit doe je door een now.json file in de root van je applicatie aan te maken en die kun je vullen met een link naar je .env file
```
"dotenv":".env",
```
- de vijde stap is het zetten van je start scripts zodat de app op kan starten nadat de build klaar is
dit doe je door een json file in de root van je applicatie aan te maken en die kun je vullen met een start script
```
    "start": "node server.js"
```
- de zesde stap voor deployment is het runnen van de build command; now 
dit voer je uit in je command line  
```
now
```
vervolgens wacht je op de confirmation dat de build successful is en dan staat je app live... hopefully :-)

dit zijn alle environment variables die wij in gebruik nemen en die ik in onze json file moest plaatsen

```
DB_URI=URL link to our database
SECRET= secret key for placing json webtokens
DB_NAME=test
DB_CHATS=chats
DB_USERS=users
DB_MATCHES=matches
REDIRECT_URI=http://localhost:3000/spotify/callback
SPOTIFY_CLIENT_ID= the id of our user client
SPOTIFY_CLIENT_SECRET=secret id for the Spotify api
```

#### Waarom Zeit?
- free-tier met alle benodigde functie ondersteuning
- hele simpele setup
- korte straightforward documentatie
- de site ziet er super cool en uit is really badass

### Conclusie

Het deployen met Zeit leek aanvankelijk heel makkelijk en straightforward, de functionaliteiten zijn er allemaal en het is heel tof. Ik liep echter op een paar problemen en de documentatie kon me er niet echt uit helpen wat wel jammer was. Ik wil er echter wel meer tijd in stoppen want dit ik wil zelf wel graag Zeit gebruiken voor persoonlijke projecten.

