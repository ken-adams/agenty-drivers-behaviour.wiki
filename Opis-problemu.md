##Opis problemu

System ma za zadanie, działając w środowisku wieloagentowym, modelować zachowanie kierowców na skrzyżowaniu w celu optymalizacji organizacji ruchu na skrzyżowaniach z sygnalizacją świetlną. 

##Wymagania
Podczas projektowania agentów reprezentujacych kierowców, należy wziąć pod uwagę różne cechy, mające wpływ na ich zachowanie na skrzyżowaniu, tj. agresja, skłonność do przejeżdzania na tzw. "późnym żółtym", przepuszczanie innych samochodów itp. Należy również wziąć pod uwagę inne czynniki, które mogą mieć wpływ na płynność ruchu, np. moc i gabaryty pojazdu, czy elementy losowe, takie jak pogoda.

##Optymalizacja
W celu optymalizacji należy zaimplementować strategie rozładowywania korków i rozwiązywania zakleszczeń na skrzyżowaniu. Mają za nie odpowiadać agenty reprezentujące sygnalizatory i sensory znajdujące się na skrzyżowaniu, reagujące inteligentnie na zaistaniałe sytuacje, np. poprzez zmianę długości lub częstotliwości zmiany świateł.
Należy też zaimplementować strategie zachowania kierowców optymalizujące płynność ruchu.

#Algorytmy
Przy wyborze algorytmów i strategii należy rozpatrzyć istniejace modele ruchu i algorytmy, takie jak algorytm SOTL i model ruchu Nagela–Schreckenberga.