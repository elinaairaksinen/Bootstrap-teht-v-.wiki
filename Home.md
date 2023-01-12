# Tervetuloa kissatietosivustolle! Sivustolla esitellään kolme eri kissanrotua. 

## Etusivulta löytyy Bootstrapin Carousel, jossa on kuvia eri kissoista. Sivuston yläkulmasta löydät valikon, joista löytyy kissarotujen nimet. Niitä klikkailemalla pääset tietosivuille. 

* Maatiainen-sivulla löytyy kaksi Bootstrapin card-komponenttia. Niistä löytyy buttonit, joista pääsee Maatiainen Ry ja Kissakirja.fi sivuille. 
* Ragdoll-sivulla on Bootstrapin accordion-komponentti. Laatikoita klikkaamalla löydät lisätietoja rodusta
* Maine coon-sivulla on Bootstrapin kolme button-komponenttia. Niitä klikkailemalla pääset eri sivustoille, joista löytyy lisätietoa Maine coonista.
* Sivuston alapuolella footer-osiossa löytyy sinisellä tekstillä "lähteet", jota klikkaamalla pääset tietosivun lähdeluetteloon.

## CSS Selectors:

">" selectoria on käytetty ragdoll.html tiedostossa värjäämään kappaletekstin siniseksi.

"+" selectoria on käytetty värjäämään footer-osiossa olevan "Lähteet" linkin violetiksi

"~" selectoria on käytetty maatiainen.html:ssä Card-osioiden kappaletekstien värjäämiseksi vihreäksi.

"[]" selectoria on käytetty lähteet.html:ssä lähdeluettelon 3. linkissä. Värjäsi linkin vaaleanpunaiseksi. (Lähdeluetteloon pääsee footerin linkistä)

## Pseudo selectors: 

:hover selectoria on käytetty ragdoll.html:ssa accordionin kohdalla. Tekstit "Kuvioinnit", "Värit" ja "Luonteenpiirteitä" värjäytyvät oranssiksi, kun hiirellä menee kohdalle.

:active selector löytyy myös ragdoll.html:stä. Otsikko "Ragdoll - Suomen suosituin rekisteröity kissarotu" muuttuu klikkaamalla siniseksi.

## Sass: 

$background-color: Asetin väriksi valkoisen, koska sivustolla on monia kohtia valkoisena. Tämän avulla voin muuttaa niitä kaikkia kerralla muun väriseksi.

