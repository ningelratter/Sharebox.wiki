**Hier die Kurzanweisungen um das System zum Laufen zu bekommen.**

***

Meldet euch bei github.com an! Und schickt und "folgt mir", so dass ich euch Rechte an meinem Quellcode geben kann. Erst dann könnt ihr auf den Quellcode zugreifen und die technischen Einstellungen tätigen.

Rechts auf der Seite auf die der Link "SSH Public Key einrichten" verweist, findet ihr 

      Need help with public keys?

Dies ist die Anleitung für das Einrichten des [SSH Public Key einrichten](https://github.com/account/ssh).

***

Dann müsst ihr über euer Terminal mit dem Befehl **git** den Anweisungen folgen, die ihr findet, wenn ihr in eurem Profil seid - dort steht die Anleitung - next Step oder so

     git config --global user.name "euerName
     git config --global user.email eureEmailadresse
     ......

Dann müsst ihr euch in eurem workspace - dort wo euer Eclipse Projekt liegt einen lokalen git-ornder (die Versionskontrolle) anlegen der Befehl müsste  

     git init 

heißen.

Mit diesem Befehl weist ihr dem lokalen Ordner zu, wo er sich die Daten holen soll. Ganz wichtig genau diesen Befehl verwenden, dass ihr auf meine Sharebox zugreift.
    
     git remote add origin git@github.com:ningelratter/Sharebox.git


Mit diesem Befehl holt ihr euch dann den aktuellen Quellcode - der wird dann in euren lokalen git-Ordner gelegt.  
  
     git pull -u origin master

***

Zum einchecken einer neuen Version (hochladen):

Erstellen einer neuen Version mit
    
     git commit -m '...'   

dabei öffnet sich der geliebte vi und ihr könntet quasi eine readme erstellen oder auch nicht. Ist vielleicht bei wichtigen Änderungen von Bedeutung.

Falls keine neuen Klassen dazugekommen sind, sondern nur der Quellcode inhaltlich geändert wurde, diesen Befehl nutzen
     
     git commit -a -m '...'  

Zum tatsächlichen einchecken

     git push -u origin master


***

Bitte totale Vorsicht mit dem Befehl 

    git checkout

wenn ihr diesen verwendet bevor ihr eure neue Version hochgeladen habt, dann überschreibt er eure aktuelle Version in Eclipse mit der, die als letzte hochgeladen wurde! 

***

