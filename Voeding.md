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

### 4.1	Universal Power 12 Volt 35Ah rechargable [Link](https://www.ebay.com/itm/Mighty-Max-12V-35Ah-U1-UPS-Battery-Replaces-30Ah-Yuasa-NPC30-12-NPC-30-12/191117520159?hash=item2c7f7ded1f:g:h3cAAOSwXi1dem6L)

+ Voltage: 12 Volt
+ Amperage: 35 AH
+ Chemistry: SLA, AGM
+ 7.68 in x 5.16 in x 7.13 in
+ Weight: 23.15 Lbs

### 4.2	6V/12V 5A/10A Solar Controller PWM Charge Regulator [Link](https://www.banggood.com/6V-or-12V-5A-or-10A-Solar-Controller-PWM-Charge-Regulator-With-Intelligent-LED-Indicator-p-1204284.html?akmClientCountry=BE&p=6M18014358398201604L&cur_warehouse=CN)

+ Oplaadmodus: PWM 
+ Systeemstroom: 5A / 10A 
+ Spanning: 6V / 12V 
+ Ingangsvermogen: ≤30W / ≤60W 
+ Overbelasting, kortsluiting : 1,5 keer nominale stroom , vijf minuten vrij; vijf minuten om te herstellen 
+ Nominale spanning nullaststroom: ≤6mA zonnecontroller.

### 4.3	DC-DC 5V 3A Power Supply Module Regulator Module 24V 12V 9V To 5V [Link](https://www.banggood.com/5pcs-DC-DC-5V-3A-Power-Supply-Module-Buck-Step-Down-Regulator-Module-24V-12V-9V-To-5V-Fixed-Output-p-1198421.html?p=6M18014358398201604L&cur_warehouse=CN)

+ Ingangsspanning: 7 - 26V 
+ Uitgangsspanning: 5V 
+ Uitgangsstroom: 3A (Max), de stroom moet binnen 1,6A worden geregeld voor lange werkdagen 
+ Conversie-efficiëntie: 96% (Max) 
+ Uitgangsrimpel: <30mV 
+ Bedrijfstemperatuur: -40 ℃ - 85 ℃ 
+ Afmetingen: 22,3 x 17 x 4,2 mm (L x B x H)

### 4.4	18V 5A Solar Panel Monocrystalline [Link](https://www.amazon.com/Renogy-50W-Monocrystalline-Solar-Panel/dp/B00DVPPFDS)

+ Output Cables: 1.12 ft  
+ Connectors: MC4 Connectors
+ Maximum Power: 50W  
+ Maximum System Voltage: 600V DC (UL)
+ Optimum Operating Voltage (Vmp): 18.50V  
+ Open-Circuit Voltage (Voc): 22.70V
+ Optimum Operating Current (Imp): 2.70A  
+ Short-Circuit Current (Isc): 2.84A
+ Weight: 9.9lbs   
+ Dimensions: 24.8 x 21.3 x 1.2


