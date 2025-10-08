#### SD-Karte Image auf dem Rechner (Mac) erstellen


##### 1. checke, wie die zu backuppende SD-Karte für den MAC heißt:

    diskutil list

Am besten einmal mit und einmal ohne eingesteckte SD-Karte aufrufen, dann kannst Du sicher sein.
Bei mir heißt sie meistens "disk1". (disk0 ist die Festplatte)


##### 2. auswerfen 

in disk99 die Nummer ersetzen

    diskutil unmountDisk /dev/disk99

##### 3. Karte lesen und Image daraus erstellen. 

Wir haben zwar 16gig-Karten, aber nutzen nur eine 8gig-Partition - deswegen hier die Methode, nur den relevanten Teil der Karte einzulesen.

Du brauchst 8gig freien Speicher auf der Platte! (disk-name ersetzen!)
Name des Images mit Datum zum nicht durcheinander kommen.
Verwende statt disk99 **r**disk99, das geht schneller. count=1910 bedeutet, dass nur die ersten 1910 4M-Blöcke (ca. 8gig) eingelesen werden.

    sudo dd bs=4m if=/dev/rdisk99 of=~/Desktop/homevisitpi0927.dmg count=1910

(Passwort = das des eigenen Rechners)

Nach ca. 20 Minuten sollte das Image fertig sein.



#### Wiederherstellen der SD-Karte aus dem Image

##### 1. check disk-Name
wie 1. oben
##### 2. unmount
wie 2. oben

##### 3. Image auf Karte schreiben
so ähnlich wie 3. oben - nur if und of (inFile und OutFile) werden vertauscht und das gesamte Image wird geschrieben (ohne count).

    sudo dd bs=4m if=~/Desktop/homevisitpi0927.dmg of=/dev/rdisk99

##### 4. Pi Umbennen 
entsprechend der Nummer auf dem brain
-> [hier im wiki](https://github.com/hansimglueck/homeVisit/wiki/Pi-umbenennen)


