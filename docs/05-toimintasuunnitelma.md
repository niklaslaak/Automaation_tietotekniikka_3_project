# Toimintasuunnitelma

## Osallistujat ja kunkin osuus

- Niklas Laak (`niklaslaak`): Kävin läpi vertaispalautetta, loin toimintasuunnitelma.md kansion, osallistuin kehityskohteiden valintaan ja kirjoitin toimintasuunnitelmaa.
- Aatu Lepola (`aatulep`) Vertauspalautteen läpikäynnin tuloksena loimme toimintasuunnitelman ja valitsimme järkevät ja tähän targettiin sopivat kehityskohteet.

## Palautteen analyysi ja kehityskohteiden tärkeysjärjestys

Projektin vertaispalautteessa sovellusta pidettiin selkeänä ja käyttäjäystävällisenä. Palautteen perusteella tärkeimmiksi jatkokehityskohteiksi 
valittiin hintojen automaattinen haku, laitteen käyttöajan rajaaminen sekä tehorajaan liittyvien virhetilanteiden selkeämpi käsittely.

Hintojen haku asetettiin ensimmäiseksi, koska se vähentäisi jokaisella käyttökerralla tarvittavaa manuaalista työtä. Käyttöajan rajaus on toisena, 
sillä se tekisi optimoinnista käytännöllisempää esimerkiksi sähköauton latauksessa. Tehorajan virhetilanteet ovat kolmantena: ne auttaisivat käyttäjää 
ymmärtämään, miksi laskenta ei onnistu tietyillä syötteillä.

Palautteet: Venni Laine 29.11.2026 ja Lassi Antikainen 30.11.2026, Moodlen vertaispalautekeskustelu. 

## Toimenpiteet

| Havainto ja merkitys | Toimenpide ja järjestys | Vastuu ja työmäärä | Onnistumiskriteeri ja tarkistustapa |
|---|---|---|---|
| Venni ja Lassi ehdottivat sähkön hintojen automaattista hakua. Nykyisin käyttäjän on hankittava ja ladattava CSV-tiedosto itse. | **1.** Selvitetään sopiva hintojen tietolähde, sen käyttöehdot ja tekninen saatavuus. Lisätään sen jälkeen painike, jolla käyttäjä voi hakea hinnat. Säilytetään CSV-tuonti vaihtoehtona. | [Vastuuhenkilö]; arvio 6–10 h, sisältäen tietolähteen selvityksen, toteutuksen ja testauksen. | Verrataan haettuja hintoja tietolähteen hintoihin. Testataan myös epäonnistunut haku: käyttäjä saa selkeän ilmoituksen ja voi edelleen käyttää CSV-tiedostoa. |
| Lassi ehdotti mahdollisuutta päättää, milloin esimerkiksi sähköautoa voi ladata. Nykyinen laskenta käyttää koko ladattua hintajaksoa. | **2.** Lisätään laitteelle aikaisin sallittu aloitusaika ja myöhäisin lopetusaika. Optimointi valitsee käyttöjaksot tämän aikaikkunan sisältä. | [Vastuuhenkilö]; arvio 4–6 h toteutukseen ja testaukseen. | Testataan esimerkiksi klo 18–07 ulottuva aikaikkuna. Tarkistetaan, että kaikki käyttöjaksot pysyvät rajauksen sisällä ja että löydetty aikataulu on annetuilla rajoilla halvin. Testataan myös tilanne, jossa käyttöaika ei mahdu aikaikkunaan. |
| Venni toivoi esimerkkiä yhteisen tehorajan ylittymisestä ja Lassi virhetilanteen näyttämistä. Käyttäjän pitää ymmärtää, miksi aikataulua ei voida muodostaa. | **3.** Tarkistetaan tehorajaan liittyvät virheilmoitukset ja täsmennetään niitä tarvittaessa. Lisätään dokumentaatioon ja testeihin esimerkit tilanteista, joissa yhden laitteen teho ylittää rajan tai kaikkia käyttöjaksoja ei saada mahtumaan aineistoon. | [Vastuuhenkilö]; arvio 2–4 h tarkistukseen, mahdollisiin muutoksiin ja testaukseen. | Testataan molemmat virhetilanteet. Sovellus ilmoittaa, ettei kelvollista aikataulua löydy, eikä esitä virheellistä ratkaisua. Lisäksi testataan tapaus, jossa laitteet voidaan ajoittaa eri aikoihin tehorajaa ylittämättä. |

