In week 1 mochten we kiezen welke case ons leuk leek om te gaan doen voor de meesterproef. Ik kreeg het CMDA-Smoelenboek project. We hadden eerst een gesprek met de opdrachtgever om te kijken wat hun wensen en ideeën zijn. Ik was er niet bij sinds ik ziek was, maar dit waren de vragen die gesteld en beantwoord werden:

Wat is uw ideaal beeld? 

* Eerst naast de deur waar ze bij zouden zitten afbeeldingen van de docent 

* Wie is deze docent, informatie tonen, feitjes zoals welke vakken maar kan ook vrijere velden zoals Sanne met CSS portretten 

* Kan ook vrije tijds informatie zijn 

* Sanne overtuigen om andere informatie erin te doen. 

* Groot rollend tv scherm (touchscreen) 1 scherm centraal 

* Aan studenten en docenten vragen 

* Mobiel kan maar hoeft niet 

Wij hebben 3 user story's gekregen, wilt u dat wij deze alle drie voltooien? 

* Uitgangspunten, in overleg sterkere user story 

Is het af of is het een prototype? 

* Hoeft niet af maar is wel “te gek” als het werkt 

 

Wilt u dat we de huisstijl aanhouden? 

* Ja als uitgangspunt 
 
Wat is de hoofd doelgroep? 

* Docent en student 

Waar kunnen wij u het best op bereiken? 

* Teams 

Waar en hoe laat is het handig dat wij vrijdags afspreken? 

* 3de verdieping bij het koffieapparaat op de bank, donderdag 13:30 

Wat zijn uw randvoorwaarden? Wat moet er echt in zitten? 

* Alles eigenlijk het liefst 

Welke content wilt u zien en heeft u een dataset voor ons? 

* Docenten kunnen het zelf invullen, afbeeldingen kunnen door ons gedaan worden maar ook door docenten zelf. 

Aanmerkingen: 

* Mensen in een rolstoel die het moeten kunnen gebruiken 

Ideeen: 

* Kan ook laten zien wie er die dag is  

Hieruit hebben we een design rationale gemaakt. Die kan je [Hier](https://github.com/lamartm/cmda-smoelenboek#debriefing) vinden.

***
Het werd mij snel duidelijk dat we hiervoor een headless CMS moeten gaan gebruiken zodat gebruikers hun gegevens kunnen invullen. Ik was hiervoor bekend met CMS'en maar had er zelf nooit mee gewerkt.

Daarom was het mij doel voor de eerste week om een werkende prototype te maken met een headless CMS. Er werd van CMD aanbevolen om Prismic te gebruiken, dus dat is wat ik ging doen. 

Ik verwachte zelf iets erg ingewikkeld, maar nadat ik de documentatie ging lezen, bleek het niet zo erg zoals ik gedacht had. Het is vrij simpel om op te zetten, en data op halen gaat op een soortgelijke manier als je bijvoorbeeld met een API zou werken. 

Persoonlijk was mijn doel voor week 1 om een werkende prototype te maken die met prismic werkt. Ik dacht niet super veel om de styling, en ging vooral kijken of het allemaal werkt.

Dit is mijn eerste prototype:
![image](https://user-images.githubusercontent.com/55801193/175436784-84a71840-3183-468a-aa6c-91c732365993.png)

En dit is de detail page hiervan:
![v1 detail](https://user-images.githubusercontent.com/55801193/175436819-3c4db95e-2f50-4121-915d-16d68a872722.png)

Je kan hieruit zien dat ik mij vooral ging focussen om alle user stories erin toe te voegen. Een docent kan je boven aan de homepage zoeken door zijn naam in te typen. Als je een connectie met een docent wilt maken, door meer informatie over hun te lezen, kan je dit doen op de detail page. Als laatst, doordat Prismic nu werkt, kan een docent zijn/haar profiel wijzigen.