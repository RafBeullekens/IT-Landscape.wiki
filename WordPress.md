![van-ons-wordpress-development-amsterdam-wordpress-logo](https://github.com/user-attachments/assets/bef81b54-a9b0-4297-a433-2f6799e4fd58)

# 1. Inleiding tot WordPress
## 1.1 Wat is WordPress
WordtPress is een programma waarmee je gemakkelijk websites kunt maken en beheren zonder dat je hoeft te kunnen programmeren.

WordPress is een CMS (Content Management Systeem). En een CMS is dus een tool voor het maken van websites zonder zelf code te hoeven schrijven.

## 1.2 Waarom zou je WordPress gebruiken?
WordPress is ideaal voor snel een professionele website te maken zonder zelf te moeten coderen. Je kiest dus een thema, voegt je eigen inhoud toe en de website is klaar.
Maar stel je kan toch coderen, dan kan je toch je eigen code toevoegen voor wat unieke dingen toe te voegen.

Het is open source, gratis en veel gebruikers die altijd nieuwe dingen maken die je zelf dan kan gebruiken voor je website.

Meer dan 40% van alle websites ter wereld gebruikt WordPress, als dat je niet overtuigd dan weet ik niet wat je wel zal overtuigen!


## 1.3 De historiek van WordPress
WordPress werd gemaakt in 2003 door Matt Mullenweg en Mike Little. WordPress begon als een blogplatform genaamd 'b2/cafelog'.

Ze hebben hier verder op gebouwd om bloggen makkelijker te maken dat uiteindelijk WordPress werd.

In 2010 werd WordPress overgedragen aan de WordPress Foundation. Zo zou Wordpress altijd gratis en open source blijven. 

-----------------------------------------------------------------------

# 2. Opstart Instructies
## 2.1 WordPress installeren
### Download WordPress
Ga naar de officiële website van WordPress om WordPress te downloaden.  
Of klik op deze [link naar de website](https://nl-be.wordpress.org/download/).

Klik vervolgens op "Download WordPress"
![image](https://github.com/user-attachments/assets/223eb11f-c457-4d34-97c2-5958c3933abe)  

### Extract de zip file
Wanneer WordPress gedownload is volg volgende stappen.  
Ga nu naar de folder waar je WordPress gedownload hebt en klik op "Extract here". (Zorg er zeker voor dat het mapje "wordpress" noemt).
![WordPressZip](https://github.com/user-attachments/assets/8841a9cd-bc2d-4c75-b9a4-63b9fedc2fd1)  

### Voeg een docker-compose.yml file toe
Nu heb je een een WordPress mapje waar bijna alles in zit om WordPress te kunnen opstarten.  
Open deze folder in VS Code. Voeg nu de 'docker-compose.yml' file van het Docker hoofdstuk toe.
![DockerComposeFileWordPress](https://github.com/user-attachments/assets/3d092972-f9ce-49e1-886a-af9b4b9e53d5)

### Start de containers met `docker-compose -d`
En ten slotte gebruiken we opnieuw de console om een Docker commando uit te voeren.  
Ga nu terug naar je CMD naar keuze, ik gebruik PowerShell. Navigeer nu naar de 'wordpress' folder.  
Voer nu het commando ´docker-compose up -d´ uit. (´up´ start alle containers in de docker-compose.yml file).  

![DockerComposeUp](https://github.com/user-attachments/assets/978e272a-52d2-450c-ac3e-c75bcf5d5535)

## 2.2 Beginnen met WordPress
Surf nu naar ´http://localhost:8000´.  
Kies je taal, ik zal voor Nederlands (België) kiezen. 
![wordpressTaal](https://github.com/user-attachments/assets/824f16c8-fe3d-4f3c-b681-b41978eb6d29)  


Vul nu de velden in naar jouw keuze. Ik zal als voorbeeld een CV maken.  
Wanneer je alles hebt ingevuld klik op 'WordPress installeren'.
![WordPressSetup](https://github.com/user-attachments/assets/c0dbd29b-444b-4a1c-ae0c-afc5ee0e1cd7)


Na dat je hebt ingelogd zal je helemaal klaar zijn om te beginnen aan je website!
![WordPressKlaar](https://github.com/user-attachments/assets/50dfcee0-ced9-4b4b-a827-9c74c74244d7)


# 3. Een CV maken met WordPress
## 3.1 De CV pagina maken.
Nu kan je eindelijk je eigen CV maken met WordPress. En hier zal ik stap per stap uitleggen hoe je dit zal doen.  
### Klik op de "Pagina's" knop in de sidebar.  
Hier zal je een overzicht van alle pagina's vinden.  

![Paginas](https://github.com/user-attachments/assets/36da0a32-e550-4b88-8dea-d7ea4d6f62ab) ![PaginaToevoegen](https://github.com/user-attachments/assets/d45f1e51-fa7b-4a3f-b75d-537e1fb5bc79)  

### Klik op "Pagina toevoegen".  
Je zal de optie krijgen om een patroon te kiezen. Ik kies hier voor het CV patroon maar je kan ook van 0 beginnen en zelf de layout van jouw website bepalen.  
![Patronen](https://github.com/user-attachments/assets/c0de897b-9cc5-4286-a857-e4a99c8f98cf)  

## 3.2 Jouw info toevoegen.  
Je kan eindelijk aan je CV (of andere website) beginnen.  
Wat je zal merken is dat WordPress je van alles laat veranderen om jouw website zo persoonlijk mogelijk te maken.
### Titel aanpassen.  
![Titel](https://github.com/user-attachments/assets/278a6e58-d4b9-490f-85af-901c07ddf3b0)

### Foto's toevoegen.
Je kan fotos toevoegen, aanpassen, vergroten/verkleinen.  
Hier is een klein voorbeeld:
![Afbeeldingg](https://github.com/user-attachments/assets/692a74e5-779e-4594-83fa-cb9de6de3ab7)

### Links naar sociale media.
Ook een link naar je LinkedIn, Instagram, ... kan je toevoegen.
![Url](https://github.com/user-attachments/assets/f622d6a8-ead1-4933-94c4-aa00f48695a8)

### En ten slotte een korte beschrijving.  
![Naamloos](https://github.com/user-attachments/assets/205c5079-8869-404a-a389-d5016441d0bf)


