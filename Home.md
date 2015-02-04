# Git Werkwijze

Maak een nieuwe branch -> Change je code -> Merge into master

Best Git client: https://code.google.com/p/gitextensions/

## Setup

Je kan ook Git(hub) plugin in Intellij gebruiken.

1. (Github.com) Settings -> Applications -> Generate new Personal Access Token
2. Selecteer alle scopes
3. Copy OAuth token
4. Download Git Extensions
5. Start -> Settings -> Plugins -> Github
6. Paste OAuth token -> Apply & close settings
7. (In toolbar) "Github" -> Fork/Clone repository
8. "Search for Repositories" -> Search for "hhbuk" -> Selecteer
9. Change Destination folder -> Clone


# IntelliJ

_Download Java 8 JDK als je dat nog niet gedaan hebt_

_Download Intellij IDEA Ultimate_

1. File -> Import Project -> Selecteer hhbuk folder
2. "Create project from model" -> Maven
3. Selecteer "Search for projects recursively", "import maven projects automatically", "Create IntelliJ IDEA modules for aggregator projects", "Keep source and test folders on reimport", "Exclude Build Directory", "Use Maven Output Directories"
4. (Optioneel) selecteer bij "Automatically download" documentation en/of sources
6. Next -> Selecteer alle maven projects 
7. Next -> Selecteer Java 1.8
8. Next -> Finish

Nu gaat die alle dependencies binnenhalen etc dus kan die even bezig zijn.

Na een tijdje zou die moeten aangeven "Spring framework files detected", Druk op configure -> OK.

Nu geeft die errors dat die methodes niet kan vinden, ga naar Settings -> Plugins -> Browse Repositories -> Zoek op "Lombok" -> Install & Restart IntelliJ.

## TomCat

1. Install TomCat (Xampp heeft Tomcat, start het niet!)
2. Run -> Edit Configurations
3. Druk op het + teken
4. Selecteer Tomcat Server -> Local
5. Geef je server een naam
6. Druk naast Application Server op "Configure"
7. Selecteer Tomcat Home
8. Browser naar je Tomcat folder (bijv F:\xampp\tomcat\) en druk op OK
9. Bij VM options: _-Xmx1024m -Xss192k -XX:MaxPermSize=256m -Dinsight-max-frames=6000_
10. Ga naar de "Deployment" tab en druk op de +/add knop
11. Selecteer "Artifact" -> "hh:war"
12. Sluit de vensters door op OK te drukken


## Deployment

_Vergeet niet eerst je Database gegevens aan te passen (zie src/main/resources/datasource-jpa-tx.xml)_

1. Druk op Run
2. Selecteer de Tomcat Server
3. Run

## Database connectie
File: src/main/resources/datasource-tx-jpa.xml

`<property name="url" value="jdbc:mysql://145.48.6.148:3306/hh_b1" />`

`<property name="username" value="hhuserb1" />`

`<property name="password" value="boem" />`