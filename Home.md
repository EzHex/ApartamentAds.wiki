# ApartamentAds

Projekto tikslas – palengvinti buto nuomos paiešką. Taip pat sistema vartotojams leis inventorizuoti turimus daiktus, bei lengvai rasti juos tarp skirtingu butų ar kambarių.

Veikimo principas – informacinę sistemą sudaro dvi dalys: internetinė aplikacija, kuria naudosis vartotojas ir aplikacijų programavimo sąsaja (angl. trumpinys API).

Vartotojas, norėdamas naudotis platformą turės prisiregistruoti. Registruotas vartotojas galės pridėti savo butus, butai turės kambarius ir kiekviename kambaryje bus galima pridėti daiktus. Bus matomas išvestinis viso buto įvertinimas, taip pat bus galima vertinti kiekvieno kambario išvaizdą. Daiktas turės nuotrauką, aprašymą ir kokybės įvertinimą. Prie daiktų bus galima rašyti komentarus, keisti kokybės įvertinimą. Vartotojai turintis užpildytus butus, galės juos skelbti. Neregistruoti nariai galės peržiūrėti skelbimus, bet matyti nuomininko kontaktus gali tik registruoti nariai.

## Hierarchija
`Butas -> Kambarys -> Daiktas -> Komentaras`

## Paleidimas debesyje
![azure_dep](https://github.com/EzHex/ApartamentAds/assets/43886777/ebc1f733-934d-46d6-91d2-f45e7ca32704)

## Puslapis
![wireframe](https://github.com/EzHex/ApartamentAds/assets/43886777/f9557b5a-52a3-4d59-82a2-0d78cfd6adc0)

## Išvados
Projektas sėkmingai pavyko. Visos užsibrėžtos sąsajos realizuotos. API sėkmingai kalba su konteineryje patalpinta duomenų baze. Kliento pasiekiamas puslapis sėkmingai naudojasi API.