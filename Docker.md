![Docker-logo](https://github.com/user-attachments/assets/62b6a407-83ca-4c19-904d-2d0dab661390)

# 1. Inleiding tot Docker

## 1.1 Wat is Docker
Docker is een programma dat helpt om apps makkelijk en snel te laten draaien op verschillende computers.

Dit doet Docker door middel van containers. Een container houdt alle bestanden en instellingen bij die een programma nodig heeft om te kunnen werken. 
Dus wanneer iemand die Docker container download zullen ze alles wat ze nodig hebben voor de app werkende te krijgen in 1 file hebben.


## 1.2 Waarom zou je Docker gebruiken?
Docker maakt het veel makkelijker om jouw app met andere te delen. Niemand hoeft door een lange wiki pagina te lezen om jouw programma werkende te krijgen! Het bespaart de gebruiker veel tijd uit omdat jij Docker gebruikt.

Maar ook voor developers is het handig. Als je als teeam ergens aan moet werken dan zorgt Docker ervoor dat je allemaal met dezelfde setup werkt.

Om een lang verhaal kort te maken, Docker helpt om sneller, efficienter en betrouwbaarder apps te maken, gebruiken en delen.

## 1.3 De historiek van Docker?
Docker is ontstaan in 2013 bij een bedrijf genaamd DotCloud. DotCloud was eigenlijk een bedrijf dat cloud diensten aanbood, maar veel van hun klanten bleken hetzelfde probleem te hebben, apps werkten misschien wel op hun computer maar niet op een andere.
Om dit probleem op te lossen kwam DotCloud met Docker.

In 2013 lanceerde ze officieel Docker 1.0. Docker werd snel heel populair onder developers. Bedrijven merkten ook dat Docker zeer handig was doordat ze sneller nieuwe versies konden maken omdat iedereen met dezelfde file werkten.


-------------------------------------------------------------------------------------------------------


# 2. Docker installeren
## 2.1 Download Docker Desktop
Via deze [link](https://www.docker.com/products/docker-desktop/) kom je op de download pagina voor Docker Desktop.
Ga naar de "Download Docker Desktop" knop en kies de optie voor jouw bestuuringssysteem.

Open de installer wanneer deze klaar is met downloaden.

![Screenshot 2025-04-02 233905](https://github.com/user-attachments/assets/dc3fff08-d6fc-4a64-9ddd-9495150b370c)

Wanneer je de installer hebt geopent klik op "Ok".

![Screenshot 2025-04-02 234248](https://github.com/user-attachments/assets/1c01c012-28a8-41ec-9cb9-44ec04534311)

En dan wacht je tot het programma klaar is met de installatie, dit kan eventjes duren.

Wanneer het klaar is zal je je computer even moeten herstarten.

![Screenshot 2025-04-02 234623](https://github.com/user-attachments/assets/c7ad7da1-cf3e-47ef-838b-779df8c2b341)

Nu is Docker Desktop gedownload, nog even en je kan Docker echt beginnen te gebruiken.

Accepteer de voorwaarden, en kies voor de aanbevolen instellingen.

![Screenshot 2025-04-02 235036](https://github.com/user-attachments/assets/46586e88-7f54-4b66-9e72-0a3fb3891ab5)

![Screenshot 2025-04-02 235116](https://github.com/user-attachments/assets/38f49cb4-5125-4379-9b11-08cd8e647fae)
# 2.2 Docker Desktop
Nu ben je klaar met het installeren van Docker Desktop. Nu zou je normaal dit te zien krijgen.
![image](https://github.com/user-attachments/assets/3aa44929-3277-4dd2-83cf-9baea1c0ec00)
Nu ben je helemaal klaar om Docker Commandos te leren.

-----------------------------------------------------------------------------------------------------------
# 3. Basis commando's
Hier leer je wat basis commando's, wat ze doen en hoe we eruit zullen zien.

## 3.1 `Docker build`
Lorem

## 3.2 `Docker run`
Lorem

## 3.3 `Docker stop`
Dit commando zal een container stoppen nadat je deze gestart hebt.

## `3.4 Docker start`
En dan gebruik je `Docker start` als je deze terug wilt opstarten.

## `3.5 Docker ps (-all)`
Lorem

## `3.6 Docker rm`
Lorem


-----------------------------------------------------------------------------------------------------------

# 4. Dockerfile
## 4.1 Wat is een Dockerfile?
Voordat ik uitleg wat een Dockerfile is zal ik eerst 2 andere concepten uitleggen (zeer kort), een Docker Image en een Docker Container. Het lijkt veel maar het is redelijk simpel.

### 4.1.1 Docker Image
Een Docker Image is een pakket waar alles in zit om een specifieke applicatie draaiende te krijgen op elk apparaat. Je kan het zien als een doos op je computer waar alles in zit om een app te kunnen draaien, zoals de app zelf, libraries en instellingen."

### 4.1.2 Docker Container
Een Docker Container is eigenlijk een draaiende Docker Image. Het is alsof je de doos hebt geopend en nu de app die erin zat op hebt gestart in de doos. Je hoeft dus niets extra te downloaden of instellingen te veranderen, want het gebruikt alles wat er in de Image zit.

### 4.1.3 En nu dan de Dockerfile
Een Dockerfile zijn instructies voor het bouwen van de Docker Image. In een Dockerfile staat er dus eigenlijk wat je in die doos moet stoppen om de app draaiende te krijgen.

Je kan het zo een beetje visualiseren:
![0_CP98BIIBgMG2K3u5](https://github.com/user-attachments/assets/1cb77f09-29ca-40fb-b75f-e13f8829c4bf)

## 4.2 Hoe ziet een Dockerfile eruit?
![441759242-f6d0d69a-629e-47b9-b3e6-bdf81afd81b0](https://github.com/user-attachments/assets/63c6f9a6-fb71-4bfd-a315-9fd10d1a1f24)

`_FROM node:20_`
Bepaalt de basis image. Hier gebruiken we Node.js 20. Dit bevat wat je nodig hebt om een Node.js app te draaien.

`WORKDIR /app`
Dit stelt de werk directory in de container in op '/app'.

`COPY package.json ./`
Dit zorgt ervoor dat package.json naar de werk diractory wordt gekopieert.

`RUN npm install`
Dit voert 'npm install' uit zodat alle afhankelijkheden uit de package.json worden geïnstalleerd.

`COPY . .`
Kopieert de rest van de bestanden die je nodig hebt naar de container.

`CMD ["node", "index.js"]`
Dit geeft het commando aan dat moet uitgevoerd moet worden wanneer de container start. Hier gebruiken we index.js.

-----------------------------------------------------------------------------------------------------------

# 5. Docker Compose
## 5.1