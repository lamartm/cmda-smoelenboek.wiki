Gebaseerd op het feedback van vorige week heb ik een nieuwe versie gemaakt:

![versie 3 begin](https://user-images.githubusercontent.com/55801193/175442662-398d6245-838d-4e35-89c4-3570314ca2b3.png)

Hierin kan je zien dat er meer docenten op het scherm te zien zijn, en dat er nu wel een filter op specialiteiten staat.

![versie 3 detail](https://user-images.githubusercontent.com/55801193/175442707-118a6a5f-4927-41a7-add7-6a0a6dab91f2.png)

Op de detail page heb ik ook meer velden toegevoegd zodat je meer over een docent kan weten.

![versie 3 animatie](https://user-images.githubusercontent.com/55801193/175443617-c7a4aa61-07fe-4b6f-ba4a-bbbe37d703b4.png)

Als leuke kleinigheidje had ik nog een verborgen animatie toegevoegd. Als je drie keer op de naam van de docent klikt, krijg je een animatie te zien van twee voor gekozen foto's die naast het blok verschijnen.

Van mijn coach kreeg ik te horen of ik ook niet een mogelijkheid kon toevoegen om alfabetisch te filteren. Dus dat je dan gaat kijken naar de voor- en achternaam van een docent, en of dat voorkomt met het geselecteerde letter filter. Als je de search filter gebruikt leek het hem ook leuk om het gedeelte dat overeenkomt met wat er is geschreven door de gebruiker, te markeren op de gefilterde docenten. Ook wou hij dat je in plaats van filteren op de precieze string dat wordt geschreven door de gebruiker, te kijken of dat wat is geschreven ergens binnen een naam van een docent zit. Hierdoor krijg je meer docenten te zien, en als een student niet precies weet hoe een docent heet, ze wel mensen krijgen te zien die een soortgelijke naam hebben. Laatst leek het hem ook leuk of er een animatie kon afspelen wanneer de gebruiker niet interacteert met de scherm.

Ik ging toen hierna een versie maken met een alfabetische filter:

![versie 3 eind](https://user-images.githubusercontent.com/55801193/175446177-d793c66b-31d3-4e5d-aebb-a8806479daf1.png)

Het leek mij goed alleen wou ik nog ervoor zorgen dat de alfabetische filter verborgen wordt door een button.

Ik ging toen naar mijn code review om te vragen of hij een manier kent om elementen random door elkaar heen te laten animeren. Dat was mijn eerste idee voor een idle animation. Ik kreeg te horen dat dit wellicht mogelijk zou kunnen zijn met de "order" property in CSS. Dit probeerde ik toen thuis uit, en het deed ook wat het hoort te doen (namelijk de elementen van plek verwisselen) alleen bleek het niet mogelijk te zijn om de animatie smooth over te laten gaan. Het ging nu zonder een animatie van A naar B. 

Dat is waarom ik besloot om voor een andere idle animation te gaan. Deze zou dan ervoor zorgen dat de elementen net als een soort wave zouden bewegen.

Ik had dit allemaal toegevoegd en kreeg dit:

![versie 3 feedback](https://user-images.githubusercontent.com/55801193/175446861-d0e3624f-39b0-4253-bf49-b72397078937.png)

Nu is de alfabetische filter verborgen met een knop aan de linkerkant, en had ik meer specialiteiten toegevoegd aan de rechter filter. Ook had ik een wave animatie toegevoegd als de gebruiker na een tijdje niet met het scherm interacteert

Tijdens mijn design review kreeg ik te horen dat de idle animation nu veels te snel gaat en best afleidend is. Hetzelfde hoorde ik ook van mijn opdrachtgever. Dit was dan zeker een punt die ik dan nog zou verbeteren. Verder werd er ook gesuggereerd of ik niet alle filters aan de linker kant kon zetten, aangezien de filters nu erg verspreid zijn en dit onhandig is op een grote scherm. Een legenda bovenaan de pagina zou handig zijn om te begrijpen dat grijs gelijk staat aan afwezig. Ze vonden ook dat het niet duidelijk was of een filter aan stond of niet, dit was ook een punt die ik kon toevoegen. Als laatst vonden ze ook dat de detail page layout wat anders kon. Sinds er veel ruimte is op een grote scherm leek het hun beter om de data binnen de detail pagina te splitsen.



