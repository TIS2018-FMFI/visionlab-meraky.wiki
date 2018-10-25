### Pripomienky od cvičiaceho:

* Vytvoriť issues ku každej úlohe, na ktorej sa pracuje!
* Trochu viac práce na skupinových stretnutiach (zapísať aj diskusiu, prípadne spolu niečo vytvoriť)

### Úlohy
* Dokončiť katalóg požiadaviek:
* * Zapracovať pripomienky
* * Doplniť obrázky(vzory)
* * Doplniť požiadavku, že používateľ bude MUSIEŤ zadať počet desatinných miest čísla, ktoré systém nameria!

* Nazbierať vzory, na ktoré bude pripravený systém (videá/obrázky). Nahrať si jednotlivé meracie prístroje na video.
* Osloviť didaktika, či má prístroje. (oslovil som, prístroje nemá, pomôže nám tým, že nás odvezie ku kolegom, ktorí majú)

***

* **Návrh systému**

**K bodu A v zadaní:** vonkajšie zariadenia, s ktorými bude systém pracovať (kamera, súbory)

**K bodu B v zadaní:** formáty súborov (config file, output file). V akom formáte budú tieto súbory, treba presne opísať.

**K bodu C v zadaní:** návrh GUI, popísať všetky okná, funkcie, spojiť sa so zadávateľom.

**K bodu D v zadaní:** Vonkajšie interfejsy: nastavenie kamery, výber kamery, vymedzenie ROI, všetky použité funkcie z OpenCV

***

**K obrazu:**
Prahovanie: úprava obrázku na čiernobielo, dynamické prahovanie: image tresholding histogram

Úprava jasu, kontrastu (lepšie oddelenie popredia od pozadia) - najlepšie pred prahovaním

***

Component diagram: rozdeliť systém na čo najviac nezávislé časti, popísať aké majú jednotlivé časti funkcie, čo robia, odkiaľ sú volané. Následne vytvoriť jednotkové testy na jednotlivé časti.

Do návrhu treba dať buď sekvenčný alebo stavový diagram!