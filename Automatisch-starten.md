## Intro
Om ervoor te zorgen dat de installatie eenvoudig en betrouwbaar werkt zou het een enorme meerwaarde zijn als alles vanzelf start wanneer de raspberry pi (computer die gebruikt zal worden in de installatie) opstart.
## Cron
Veel Linux gebruikers kennen cron waarschijnlijk wel. Dit is een eenvoudig systeem om een script op bepaalde tijden te laten lopen. Perfect voor mijn toepassing dus. Het enige probleem is dat het niet werkt en problemen debuggen iets moeilijker zijn dat in normale omstandigheden.
Maar na debuggen bleek mijn eerste probleem de python virtual environment te zijn. Dit is niet echt een probleem aangezien ik voor het eenvoudig te maken gewoon de binary file in de virtualenv directory kan gebruiken om het probleem op te lossen. En op die manier kwam ik bij het echte probleem. 
```Can't initialize GTK backend in function 'cvInitSystem'```
Open CV verwacht een display om naar te sturen maar aangezien die er niet is voor een cron job werkt het niet.
De documentatie van cron legt uit dat je gebruikt kan maken van "env DISPLAY:0" afhankelijk van je display. Maar dit werkt niet wanneer het programma wordt uitgevoerd bij een reboot voor een user login. 
## Autostart
Aangezien cron mij niet de gewenste resultaten kan geven ging ik opzoek naar een andere manier.
Met de hulp van https://learn.sparkfun.com/tutorials/how-to-run-a-raspberry-pi-program-on-startup#method-2-autostart kon ik eigenlijk relatief eenvoudig een autostart script schrijven en wonder boven wonder. Het werkt! In deze tekst kan ik niet uitdrukken hoe blijk ik was dat het na uren zoeken eindelijk werkte.