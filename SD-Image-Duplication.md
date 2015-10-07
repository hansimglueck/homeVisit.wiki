#### SD-Karte Image auf dem Rechner (Mac) erstellen


#####1. checke, wie die zu backuppende SD-Karte für den MAC heißt:

    diskutil list

Am besten einmal mit und einmal ohne eingesteckte SD-Karte aufrufen, dann kannst Du sicher sein.
Bei mir heißt sie meistens "disk1". (disk0 ist die Festplatte)


#####2. auswerfen (weiß garnicht genau, ob es muss - funktioniert aber;) - natürlich disk99 mit deiner nummer ersetzen

(mit sudo?)

    diskutil unmountDisk /dev/disk99

#####3. Karte lesen und Image daraus erstellen. Du brauchst 16gig freien Speicher auf der Platte! (disk-name ersetzen!)
Name des images mit Datum zum nicht durcheinanderkommen.

(auch ohne sudo?)

    sudo dd if=/dev/disk99 of=~/Desktop/homevisitpi050315.dmg

(Passwort = das des eigenen Rechners)

#####4. lange warten (ca. 1h). nach "enter" passiert nix mehr in dem Fenster, läuft aber.



#### Wiederherstellen der SD-Karte aus dem Image

1. wie A)1.
2. wie A)2.

3. so ähnlich wie A)3. - nur if und of (inFile und OutFile) werden vertauscht und bs=1m (keine Ahnung wofür das steht)

    sudo dd bs=1m if=~/Desktop/homevisitpi050315.dmg of=/dev/disk99

