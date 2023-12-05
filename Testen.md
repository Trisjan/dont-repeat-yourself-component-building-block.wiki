# Responsive design
Ik heb gebruik gemaakt van polypane om zo 3 verschillende schermen te zien van mijn website en te zien hoe deze werkt.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/36b398f9-c986-4dd5-86c7-0115892ae0e3)

Dit is de eerste test en hier kwam ik erachter dat de afbeelding te groot is op de mobiele versie. Deze heb ik hierna aangepast

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/1100c137-a034-4567-8417-74ffe436f242)

# Lighthouse test
Voor het testen op performance en accessability heb ik lighthouse gebruikt om hiermee een inzicht te krijgen hoe ik er voor sta.

## Performance test resultaten
Wat betreft de performance staat mijn component er goed voor. Ik heb zelf ook gebruik gemaakt van de lazy loading property om de afbeeldingen buiten beeld nog niet in te laten laden.

<img src="https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/a9418e8d-8d4c-4188-9f2f-90077f20087e" width=80%>

## Accessability
Bij het testen van de accessability scoorde ik ook hoog maar kwam ik erachter dat ik mijn pagina nog geen title had gegeven in de header.

<img src="https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/3538b424-377c-44b3-9f5c-b450c329448c" width=80%>

Dit heb ik na de test wel gedaan en heb opnieuw getest.

<img src="https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/bc0fa51c-1a70-4fb1-a629-1afa7429102f" width=80%>

# No JS test
Bij progressive enhancement hoort het kunnen blijven functioneren wanneer de javascript uit staat. Bij het testen heb ik niks zien verdwijnen en zag mijn site er als volgt uit

<img src="https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/af185e0a-7d81-4929-9130-ae2cad9d245d" width=80%>

# User test
Ik heb als usertest een test scenario geschreven en deze luidt als volgt: "Scroll door de carrousel heen"

## Ivar
Ivar heeft de test uitgevoerd en heeft de volgende issues gevonden:
- Design is inconsistent
- Ik kan er niet doorheen tabben

## Emona
Emona heeft de test uitgevoerd en heeft de volgende issues gevonden:
- Card design is inconsistent
- Je kan niet goed erdoorheen scrollen met muis, touchpad wel