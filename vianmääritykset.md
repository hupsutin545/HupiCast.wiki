# HupiCast – vianmääritys

Tämä ohje auttaa ratkaisemaan HupiCastin ja HupiCastTV:n yleisimpiä ongelmia. Kokeile ohjeita järjestyksessä.

## 1. HupiCastTV ei löydy

**Oire:** Puhelinsovellus ei löydä televisiota laitehausta.

**Mahdollisia syitä:**
- Laitteet eivät ole samassa Wi-Fi-verkossa.
- HupiCastTV ei ole käynnissä.
- Reititin estää laitteiden välisen liikenteen.
- Verkon palveluiden etsintä ei toimi.

**Ratkaisu:**
1. Käynnistä HupiCastTV uudelleen.
2. Varmista, että molemmat laitteet ovat samassa lähiverkossa.
3. Tarkista, ettei reitittimessä ole käytössä asiakaseristystä.
4. Yritä etsiä televisio uudelleen.

## 2. Parituskoodi ei toimi

**Oire:** Puhelin ei saa yhteyttä televisioon parituskoodilla.

**Ratkaisu:**
1. Tarkista, että käytät HupiCastTV:n nykyistä kuusinumeroista koodia.
2. Käynnistä tarvittaessa HupiCastTV uudelleen ja etsi laite uudestaan.
3. Varmista, että puhelin muodostaa yhteyden oikeaan laitteeseen.

## 3. Näytönpeilaus ei käynnisty

**Oire:** Peilaus ei ala, vaikka televisio löytyy.

**Ratkaisu:**
1. Hyväksy Androidin näytönkaappauslupapyyntö.
2. Tarkista, että HupiCastilla on tarvittavat käyttöoikeudet.
3. Sulje sovellus ja käynnistä se uudelleen.
4. Tarkista Android Studion Logcat-lokit, jos ongelma jatkuu.

## 4. Televisiossa ei näy kuvaa

**Oire:** Yhteys muodostuu, mutta TV-näyttö pysyy tyhjänä.

**Ratkaisu:**
1. Tarkista, että HupiCastTV on edelleen käynnissä.
2. Varmista, että yhteys muodostuu TCP-porttiin `8765`.
3. Tarkista, että molemmat sovellukset käyttävät samaa tiedonsiirtoprotokollaa.
4. Käynnistä peilaus uudelleen.

## 5. Yhteys katkeaa

**Oire:** Kuva pysähtyy tai yhteys katkeaa kesken peilauksen.

**Ratkaisu:**
1. Tarkista Wi-Fi-verkon vakaus.
2. Pidä laitteet samassa lähiverkossa.
3. Tarkista, ettei palomuuri estä TCP-portin `8765` liikennettä.
4. Käynnistä molemmat sovellukset uudelleen.

## 6. Kuva on hidas tai nykii

**Oire:** Näytön kuva päivittyy hitaasti tai nykii.

**Mahdollisia syitä:**
- Heikko Wi-Fi-yhteys.
- Suuri kuvakoko tai lähetyksen kuormitus.
- Vastaanottavan laitteen suorituskyky.

**Ratkaisu:**
1. Siirrä laitteet lähemmäs Wi-Fi-reititintä.
2. Sulje tarpeettomat sovellukset molemmista laitteista.
3. Tarkista, että verkko toimii vakaasti.

## 7. Sovellus sulkeutuu itsestään

**Oire:** HupiCast tai HupiCastTV kaatuu.

**Ratkaisu:**
1. Käynnistä sovellus uudelleen.
2. Käynnistä laite uudelleen.
3. Tarkista Android Studion Logcat-virheet.
4. Varmista, että sovelluksessa on tarvittavat oikeudet ja että käytössä oleva Android-versio on tuettu.

## 8. Virheen ilmoittaminen GitHubissa

Jos ongelma jatkuu, avaa GitHub-repositoriossa uusi **Issue**.

Sisällytä ilmoitukseen:
- Ongelman kuvaus.
- Käytössä oleva Android-versio.
- Käytetty laite.
- Ongelman toistamiseen tarvittavat vaiheet.
- Mahdollinen virheilmoitus tai Logcat-loki.

Älä julkaise ilmoituksessa salasanoja, parituskoodeja tai muita yksityisiä tietoja.

## Yhteenveto

Useimmat yhteysongelmat kannattaa aloittaa selvittämällä Wi-Fi-yhteys, HupiCastTV:n tila, parituskoodi ja TCP-portin `8765` saavutettavuus.

Jos ongelma jatkuu, tarkista sovelluksen lokit ja ilmoita virhe GitHub Issuessa.