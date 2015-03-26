##Wstęp
W tym dokumencie są przedstawione założenia na temat systemu, które mają na celu spełnić wymagania funkcjonalne.

##Agenty
Agentami w systemie będą:
* kierowcy (samochody)
* sygnalizatory
* sensory na skrzyżowaniach

##Modele ruchu i strategie
* model Nagela-Schreckenberga - teoretyczny model symulacji ruchu drogowego
  - wyjaśnia w jaki sposób powstają korki, bez wpływu zewnętrznych czynników, a jedynie w wyniku zatłoczenia na drodze
  - model minimalistyczny
* algorytm SOTL - Self-Organising Traffic Lights
  - światła dostosowują się do sytuacji na skrzyżowaniu
  - daje preferencje samochodom, które czekały dłużej i kolumnom samochodów

W systemie wykorzystamy model ruchu Nagela-Shreckenberga, głównie w celu symulacji powstawania korków.


##Technologia