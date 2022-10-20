# Wat?
De lookuptable voor camerapunten waar al een ray voor gecast is, en dus al een positie in de ruimte voor beschikbaar is

# How to use
Kopieer de gebouwde release dll naar de unity asset map.
Gebruik "using LookupNamespace" bovenaan je script.

Intialise de class met de resolutie in de breedte en hoogte van het scherm.

Een mogelijk al gecast punt kan opgevraagd worden met (naam).LookUp(int x, int y). De x en y zijn de x en y coordinaten van de pixel in in de camera.
De return type hiervan is Vector3?. Er zal zelf dus nog gecheckt moeten worden of de hij null is of niet.

Om een gecast punt in de array op te slaan kan (naam).PutInTable(int x, int  y, Vector3 location) gebruikt worden. Hier zijn de x en y wederom weer de coordinaten van de pixel van de camera en de location is een Vector3 met de locatie in unity (aanvullen met normalisatie gps oid)


# Design choices:
We hebben hier voor een 2dimensional array van vector3? gekozen. Dit omdat we kunnen indexen op de array met pixels van het camerabeeld.
Een alternatief had hier floats geweest in een dictionary van dictionary's en genormaliseerde waarden tussen 0 en 1. We hebben hier uiteindelijk niet voor gekozen omdat we dan met een kleine aanpassing van het aantal pixels al andere floats krijgen en de dictionary erg vol wordt met nutteloze waarden of we moeten logica maken dat iets dichtbij genoeg is. Een dictionary zelf is echter al langzamer dan een 2dimensionale array dus als hier nog logica bovenop zou moeten om te checken in de dictionary of er waarden in de buurt liggen woog de tijdswinst van de lookup niet meer op tegen de tijd die de lookup kost.

Verder hebben we voor de datastructuur Vector3? gekozen. Dit omdat het type vector3 niet nullable was en werd geinstantieerd naar x = y = z = 0. We wilde echter wel een nullable type hebben zodat we makkelijk het onderscheid kunnen maken of een ray wel of niet al gecast is.