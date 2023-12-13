# ApartamentAds

Projekto tikslas – palengvinti buto nuomos paiešką. Taip pat sistema vartotojams leis inventorizuoti turimus daiktus, bei lengvai rasti juos tarp skirtingu butų ar kambarių.

Veikimo principas – informacinę sistemą sudaro dvi dalys: internetinė aplikacija, kuria naudosis vartotojas ir aplikacijų programavimo sąsaja (angl. trumpinys API).

Vartotojas, norėdamas naudotis platformą turės prisiregistruoti. Registruotas vartotojas galės pridėti savo butus, butai turės kambarius ir kiekviename kambaryje bus galima pridėti daiktus. Bus matomas išvestinis viso buto įvertinimas, taip pat bus galima vertinti kiekvieno kambario išvaizdą. Daiktas turės nuotrauką, aprašymą ir kokybės įvertinimą. Prie daiktų bus galima rašyti komentarus, keisti kokybės įvertinimą. Vartotojai turintis užpildytus butus, galės juos skelbti. Neregistruoti nariai galės peržiūrėti skelbimus, bet matyti nuomininko kontaktus gali tik registruoti nariai.

## Hierarchija
`Butas -> Kambarys -> Daiktas -> Komentaras`

## Paleidimas debesyje
![azure_dep](https://github.com/EzHex/ApartamentAds/assets/43886777/ebc1f733-934d-46d6-91d2-f45e7ca32704)

## Puslapiai (UX)
![Home](https://github.com/EzHex/ApartamentAds/assets/43886777/27af6fdd-9da2-4804-9b88-8f4b2ac823fd)

![Ads](https://github.com/EzHex/ApartamentAds/assets/43886777/36d6f576-3c09-422a-90a8-09651de5cbf8)

![Apartments](https://github.com/EzHex/ApartamentAds/assets/43886777/7e5b2562-d57a-4c6a-9b6d-dff5c57ea455)

![ViewApartmentRoom](https://github.com/EzHex/ApartamentAds/assets/43886777/ad110226-1a0b-4cd9-9b34-eee10a6ff8aa)

![ViewObjectComments](https://github.com/EzHex/ApartamentAds/assets/43886777/3ff00ab2-329c-49c3-a7ba-f87e1192c58b)

## Išvados
Projektas sėkmingai pavyko. Visos užsibrėžtos sąsajos realizuotos. API sėkmingai kalba su konteineryje patalpinta duomenų baze. Kliento pasiekiamas puslapis sėkmingai naudojasi API.