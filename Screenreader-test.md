## Screenreader test 9292.nl

Voor een screenreader is het belangrijk dat de html semantics goed is. Het is bijvoorbeeld belangrijk dat er alt attributen bij een img in staan. Uit de lighthouse test was al gekomen dat er bij alle img elementen een alt atribuut staat. Maar een paar linkjes in de vorm van symbolen hadden geen alt attribuut.

Het is belangrijk dat er de juiste aria labels in staan en de juiste role. 

De screenreader gaat de DOM af dus het is belangrijk dat de DOM volgorde is zoals je wilt dat de screenreader het zal gaan voorlezen.
Zorg ervoor dat de screenreader toegang heeft tot de hele pagina, en geen dingen overslaat, tenzij het onbelangrijk is.

Bij de 9292.nl website vond ik het onhandig dat onderaan als ik een van de sections selecteer met mijn tab, en de screenreader leest: 'Mijn 9292
Alles wat je moet weten bij de hand: Thuis & onderweg. Meer' dat ik daarna niet gelijk op enter kan drukken voor meer, maar dat ik eerst nog een tab moet drukken om vervolgens weer 'Meer' te horen, en daarna pas op enter kan klikken. Ik zou het gewoon gelijk willen kunnen aandrukken als er al 'Meer' gezegd wordt.