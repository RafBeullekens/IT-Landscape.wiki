<p align="center">
  <img src="![mongodb_thumbnail (1)](https://github.com/user-attachments/assets/0b7e85ec-0a2c-4168-af97-9ab712d7f936)" alt="beschrijving" width="400"/>
</p>

# 1. Inleiding tot MongoDB

## 1.1 Wat is MongoDB
MongoDB is een programma dat helpt om informatie op een makkelijke manier op te slaan.
MongoDB is een NoSQL-database, dus het gebruikt geen tabellen maar in plaats daarvan gebruikt het documenten. Deze documenten kun je makkelijk aanpassen, zonder dat je eerst een ingewikkeld schema hoeft te maken.

## 1.2 Waarom zou je MongoDB gebruiken?
MongoDB is ideaal als je werkt aan moderne apps die veel data verwerken.
Voor developers is het fijn omdat je snel dingen kunt opslaan zonder je druk te maken over regels en structuren zoals in SQL databanken. Ook kan MongoDB makkelijk meegroeien als je app meer gebruikers krijgt.

## 1.3 De historiek van MongoDB?
MongoDB werd in 2009 ontwikkeld door 10gen. Ze zagen dat veel bedrijven moeite hadden met het opslaan van grote hoeveelheden data op de traditionele manier met SQL.

Daarom hebben ze een eigen database gebouwd die flexibeler is en met documenten werkt. Deze database werd later dan MongoDB genoemd. In 2009 werd MongoDB open source en sinds dien is het snel gegroeid tot 1 van de populaisrte NoSQL-database.

In 2013 veranderde 10gen zijnn naam officieel naar MongoDB Inc.

## 1.4 Prakische toepassingen
- Realtime analytics, zoals een dashboard.
- Online webshops
- Mobiele apps
- Content Management Systemen, zoals WordPress

# 2 Installatie met Docker en Docker Compose
## 2.1 Docker Compose file maken
Begin met het maken van een `docker-compose.yml` file.  
Ik heb een basis voorbeeld file gemaakt die je makkelijk kan overnemen.  
![S1](https://github.com/user-attachments/assets/44ef966b-3982-474e-9e4e-c5eb1883041a)  

### Korte uitleg over de file  
`image: mongo`: Dit zal de officiële Docker image van MongoDB gebruiken.  

`container_name`: Naam van de container. Deze kan je zelf kiezen.  

`ports: 27017:27017`: Hierdoor kan je via je browser naar `localhost:27017` surfen. 27017 is de standaard poort van MongoDB maar je kan zelf een poort kiezen zolang deze vrij is.  

`volumes: mongodb_data:/data/db`: Dit zal er voor zorgen dat je data opgeslagen blijft zelfs als de container sluit.  

`enviromnent`: Stelt de gebruikersnaam en wachtwoord in bij de opstart.  

`ME_CONFIG_MONGODB_SERVER: mongodb`: Hier wordt Mongo Express gekoppelt aan de MongoDB container.  

## 2.2 De containers opstarten
Wanneer je Docker Compose file klaar is kan je ze opstarten.  
Dit doe je door PowerShell te openen en navigeren naar de folder waar je Docker Compose file in zit.  
En vervolgens gebruik je `docker-compose up -d` om alles op te starten.  
![S2](https://github.com/user-attachments/assets/91d8acf9-9159-4dd5-8f99-ad8445e2d3a1)

## 2.3 Basis beheer acties voor MongoDB
### Een back-up maken.
`docker exec -it mongodb mongodump --out=/data/backup`  

### Een back-up eruit halen
`docker cp mongodb:/data/backup ./backup`  

### Data bekijken.
Zoals je gezien hebt toen we de Docker Compose file hebben gemaakt stond er "volumes: mongodb_data:/data/db".  
Met het volgende commando kan je deze data checken:  
`docker volume inspect mongodb_data`

## 2.4 Beheer software  
In onze Docker Compose file gebruiken we MongoDB Express.  
Mongo Express is een eenvoudige webinterface voor het beheren van MongoDB. Je kunt ermee databases bekijken, documenten bewerken en collecties beheren zonder de command-line te gebruiken. Het draait in een aparte container en maakt verbinding met MongoDB.

### 2.4.1 MongoDB Express gebruiken
In de Docker Compose file hebben we de poort '8081' gebruikt. Dus om MongoDB Express te gebruiken surf je naar `http://localhost:8081/`  
Wanneer je dit doet zal je moeten inloggen, deze gegevens staan ook in de Docker Compose file.  
![S4](https://github.com/user-attachments/assets/624b26a3-f0b4-4a4e-8d17-6efe6426ec06)


### 2.4.2 Een nieuwe databank maken
Nu dat je bent ingelogd krijg je de interface van MongoDB Express te zien.  
Nu kan je bijvoorbeeld een databank maken zonder commando's nodig te hebben.  

Kies de naam van je databank, dan klik op "+ Create Database"
![S6](https://github.com/user-attachments/assets/449929f9-4f69-486f-91a6-e733b1deb0f1)

