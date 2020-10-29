# Voeding
## Gebruikte onderdelen
We maken gebruik van een:
+ Universal Power 12 Volt 7Ah Rechargable
+ 6V/12V 5A/10A Solar Controller PWM Charge Regulator
+ DC-DC 5V 3A Power Supply Module Buck Step Down Regulator Module 24V 12V 9V To 5V 
+ 18V 5A Solar Panel Monocrystalline

## Schema

## Werkingsduur
Raspberry pi 4 = 3,4W
24 uur op een dag

__Berekeningen Accu:__

3.4w x 24 uur = 81.6 Wh
Omdat vermogen (watt) = spanning (V) maal stroom (A), heeft u per dag met een 12 volt accu dus 81.6/12 = 6,8 Ah nodig.
Stel, u wilt twee dagen overbruggen. U heeft dan een 12 volt accu van tenminste 2 maal 6.8 = 13,6 Ah nodig. Omdat een loodaccu nooit helemaal mag worden ontladen, maar tot gemiddeld maximaal 50%, heeft u zeker een accu nodig van 30Ah.

__Berekeningen zonnepanelen:__

Als er na 2 dagen weer 4 uur (vollicht) zon is, dan moet de accu gedurende deze 4 uur weer helemaal worden bijgevuld om de volgende twee zonloze dagen te kunnen overbruggen. Per twee dagen gebruiken we 2 maal 81,6 = 163,2 Wh, dus de capaciteit van het zonnepaneel moet 163,2 Wh / 4 uur = 40,8 Watt zijn. Omdat het vermogen van panelen altijd wordt opgegeven op basis van het theoretisch haalbare vermogen, kiezen we zonnepanelen met wat meer vermogen. 




