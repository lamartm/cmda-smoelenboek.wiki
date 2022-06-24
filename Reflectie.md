## Web App From Scratch
De user interface is gemaakt met het idee om het toegankelijk te maken voor mensen met een beperking. Buttons zijn groot genoeg dat het ook op een grote scherm goed te gebruiken is. We hadden vaker getest om te kijken of onze UI goed te gebruiken is. Er is duidelijk erover nagedacht en erop geïtereerd. We hadden uiteindelijk de JS code uit elkaar gehad en in aparte files gezet om zo meer modular te werken. Ook werden alle filters een partial in de HTML. Hierdoor is de main page wat meer overzichtelijk. We werken met Prismic wat een REST API aanlevert. Hiervan krijgen we data, wat we vervolgens tonen op de pagina's.

## CSS To The Rescue
We waren erg experimenteel met de animaties de hadden toegevoegd op de site. Wel deden we dit met de gedachte dat het allemaal een geheel moet vormen. Buttons hebben allemaal dezelfde vorm, waardoor het duidelijk is voor de gebruiker wat geklikt kan worden en wat niet. Ik ging tijdens CSS To The Rescue experimenteren met animaties. Dit heb ik hier weer gedaan met de wave animatie die afspeelt wanneer de gebruiker niet met het scherm interact. 

## Browser Technologies
De applicatie werkt eigenlijk alleen voor een specifiek device en voor 1 gebruiker. Je zal bijna altijd dezelfde context hebben waarin de site gerunned wordt. Daarom was er niet echt de behoefte om aan meerdere devices te denken en als JS niet werkt, sinds het altijd zal runnen op dezelfde device.

## Progressive Web Apps
We werken veel met server side rendering met het opzetten van de site door middel van Express en het tonen van pagina's met EJS, van de server halen we ook de data vandaan. We halen het op van Prismic en tonen het door middel van Express en EJS op de pagina. We waren er niet op gekomen om een service worker te implementeren. Qua critical rendering path scoort de site hier vrij hoog op:

![image](https://user-images.githubusercontent.com/55801193/175455270-3c7b89dd-61dc-46a5-a3ea-dc5d111f079c.png)

## Real Time Web
We hebben niet echt iets voor Real Time Web gedaan aangezien ons project er niks mee te maken had. Er is maar 1 device waar de site op zal staan en draaien en er is daarom geen reden om met sockets te werken. Er is nergens in het project waar er meerdere gebruikers iets kunnen doen of dat er iets real time zou gebeuren.

## Human Centered Design
Er is hier wel echt gedacht over mensen met een beperking, namelijk mensen die moeite hebben om hogere gebieden op het scherm te bereiken. Dit hebben we opgelost door alle buttons links onderaan te zetten. Niks waarmee je kan interacteren is buiten bereiken. We wouden dit nog ook accessible maken voor blinde mensen, maar aangezien er geen toetsenbord aan het scherm aangesloten kan worden en er geen mic is voor voice command, werd het snel duidelijk dat dit niet mogelijk zal zijn. We hebben elke week getest met onze opdrachtgever, coach en andere binnen de reviews. De buttons waren altijd geïtereerd binnen de test sessies. Ook hadden we gekeken om mensen met een beperking te helpen door twee up en down buttons te hebben die het scherm naar boven of naar beneden scrollen. Er is meer ruimte boven de pagina toegevoegd zodat een gebruiker naar boven kan scrollen zodat ze lastig te bereiken docenten kunnen selecteren. 