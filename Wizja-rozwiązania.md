##Wstęp
W tym dokumencie są przedstawione założenia na temat systemu, które mają na celu spełnić wymagania funkcjonalne.

##Agenty
Agentami w systemie będą:
* kierowcy (samochody) - agenci reprezentujący samochody na skrzyżowaniu będą poruszali się drogą, wybierali pas, na którym wjadą na skrzyżowanie i wykonywali manewry na skrzyżowaniu. Będą mieli atrybuty decydujące o ich prawdopodobnym zachowaniu w rożnych sytuacjach:
  + agresja - prawdopodobieństwo wjechania za sygnalizator na czerwonym świetle
  + zmęczenie/opieszałość - prawdobodobieństwo zwalniania/zatrzymywania się
  + gabaryty pojazdu - wpływ na zajmowaną przestrzeń, a więc na zagęszczenie na drodze
* sygnalizatory - agenci reprezentujący sygnalizatory będą cyklicznie zmieniały światła. Będą się komunikowały z sensorami wykrywającymi np. zakleszczenie lub zwiększony ruch i będą podejmowały decyzję o zmianie strategii zmiany świateł
* sensory na skrzyżowaniach - agenci reprezentujący sensory będą badały zagęszczenie na drodze i informowały o nim sygnalizatory. Będą też wykrywały zakleszczenia na skrzyżowaniu i zmiany warunków atmosferycznych.

##Modele ruchu i strategie
* model Nagela-Schreckenberga - teoretyczny model symulacji ruchu drogowego
  - wyjaśnia w jaki sposób powstają korki, bez wpływu zewnętrznych czynników, a jedynie w wyniku zatłoczenia na drodze
  - model minimalistyczny
* algorytm SOTL - Self-Organising Traffic Lights
  - światła dostosowują się do sytuacji na skrzyżowaniu
  - daje preferencje samochodom, które czekały dłużej i kolumnom samochodów

W systemie wykorzystamy model ruchu Nagla-Shreckenberga, głównie w celu symulacji powstawania korków, natomiast algorytm SOTL do strategii zmiany swiateł. 
Model Nagla-Schreckenberga będzie rozszerzony o atrybuty kierowcy, takie jak zmęcznenie, wpływające na prawdopodobieństwo zwolnienia bez powodu lub zatrzymania się. 
Algorytm SOTL będzie rozszerzony przez atrybuty takie jak agresja, które będą wpływały na prawdopodobieństwo wjechania na skrzyżowanie bez możliwości zjechania z niego. 
Strategia zmiany świateł będzie też wykorzystywać agentów będących sensorami na skrzyżowaniu, wykrywającymi np. zakleszczenie i będzie szybciej zmieniała światło dla samochodu powodującego zakleszczenie.


##Technologia
Brane przez nas pod uwagę frameworki wieloagentowe, to do tej pory:
* JADE - framework do tworzenia systemów wieloagentowych w Javie. Dostarcza
 - śrowodiska wykonynywania agentów
 - biblioteki do tworzenia agentów używając dziedziczenia
 - zestaw narzędzi graficznych do monitorowania i zarzadzania platforma z agentami
* FLUXY - lekki framework napisany w Pythonie
 - abstrahuje od warstwy komunikacji
 - bazuje na modelu AGR (Agent/Group/Role) - agenci są pogrupowani i odgrywają role

Po zapoznaniu się z możliwościami dostępnych frameworków wieloagentowych i wzięciu pod uwagę wymagań projektowych, zdecydowaliśmy stworzyć własne środowisko wieloagentowe bazujące na obiektach w języku Java, bez użycia żadnych dodatkowych frameworków.

##Symulacja
Symulacja będzie się odbywać na skrzyżowaniu dwóch dróg jednopasmowych.