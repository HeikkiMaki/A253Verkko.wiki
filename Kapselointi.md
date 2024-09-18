# Kapselointi
Tietoliikenteessä käytetään samanaikasesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, IP-osoitteet IP-protokollaan. Usein puhutaan protokolla pinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jota hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule). 

![INDERNER drawio](https://github.com/user-attachments/assets/9bcdc21e-9f12-467b-9f5e-8925d21222cd)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol).Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaa muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimi kaksi protokollaa: **TCP( Transmission Control Protocol)** ja UDP (User Datagram Protocol)**. Niiden tehtävä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin ( packet). Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo paketia lähettävän ja vastaanottava ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (Internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamiseen. **PING (Packet Internet Grapher)** Käyttää ICMP-protokollaa **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteuden ylläpidon. (D-luokan osoitteet). **GRE (Generic encapsulation) mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toimintaa. 

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

![kapsulointi piilossa](https://github.com/user-attachments/assets/9df89f37-ef11-4eb0-91bd-b9b07e26220c)

Kuvassa näkyy kapseloinnin periaate. Ethernet-kehys kuljettaa IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä on taas sovelluksen protokolla, esim http tai https. Jokainen kerros lisää dataa omat **otsakkeens (header)** TCP porttinumero, IP-osoitteen ja verkkokortti MAC-osoitteen. Termiä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reitiys tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketit (socket) tarkoittaa sananmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden tiedot IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero. Esim, web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitteen ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa oman IP-osoitteen IP-datagrammissa ja sen portin numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komenolla `netstat`. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`  

```shell
  TCP    0.0.0.0:49681          A253-17:0              LISTENING
  TCP    0.0.0.0:49738          A253-17:0              LISTENING
  TCP    0.0.0.0:49741          A253-17:0              LISTENING
  TCP    127.0.0.1:49734        A253-17:49735          ESTABLISHED
  TCP    127.0.0.1:49735        A253-17:49734          ESTABLISHED
  TCP    127.0.0.1:58386        A253-17:0              LISTENING
  TCP    127.0.0.1:59261        A253-17:0              LISTENING
  TCP    172.26.0.1:139         A253-17:0              LISTENING
  TCP    192.168.253.117:139    A253-17:0              LISTENING
  TCP    192.168.253.117:7680   A251-00:51745          TIME_WAIT
  TCP    192.168.253.117:7680   A251-10:63705          TIME_WAIT
  TCP    192.168.253.117:7680   A251-16:63788          TIME_WAIT
  TCP    192.168.253.117:7680   A253-08:56153          TIME_WAIT
  TCP    192.168.253.117:7680   A253-10:50283          TIME_WAIT
  TCP    192.168.253.117:56643  20.199.120.85:https    ESTABLISHED
  TCP    192.168.253.117:56715  stara-sccm:10123       ESTABLISHED
```
Jos tilana on `ESTABLISHED` koneesta on aktiivinen yhteys toiseen koneeseen. `TIME_WAIT`-tila kertoo että yhtettä ollaan lopettamassa, mutta odotetaan vielä mahdollisesto puutuvia paketteja. `CLOSE_WAIT`-tilassa on yhteyden aloittaja on ilmoittanut katkaisevan yhteiden, mutta odottaa toisen pään ilmoittavan myös yhteyden katkaisemisesta. `LISTENING` kertoo, että koneesa on palvelinsovellus, joka käyttää porttia ja ottaa yhteyksiä ulkopuolelta.
![Soketti drawio](https://github.com/user-attachments/assets/7aeca76c-b9a4-435d-b981-dfefc056c0a7)

Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) ja porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan jokin yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat Windows-koneissa yli 10 000. Soketit esitetään usien muodossa _IP-osoite_`:`_porttinumero_

#Osoitteenkääntöpalvelu
Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan internet-liikennettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internettiin. IPv4-toteutuksissa tämä tehdään yleensä reitittimeen asennetun NAT-palvelimen (Network Address Translarion) avulla. Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100 kpl julkisia IP-osoitteita, jotka annetaan koneille silloin, kun ne liikennöivät internettiin. Nykyisin kuitenkin käytetään NAPT-palvelua (Network Address and Port Translation), jossa kaikki sisäverkon koneet käyttävät internet-liikenteessä reitittimen julkisia IP-osoittetta ja muutettua porttinumeroa. Tässä saatetaan käytää myös lyhennettä PAT (Port Address Translation). Arkikielessä termiä on yleensä pelkkää NAT. 
 
![Soketti-Page-2 drawio](https://github.com/user-attachments/assets/48b4039d-8247-41f3-a9e8-a402844614df)

Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottaja on Reititin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim 10 000 eteenpäin. Yhteyksien ylläpito perustuu yksinkertaiseen taulukoon:

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja Muutettu | Muutettu Lähettäjä | Muutettu Vastaanottaja |
|---|---|---|---|
192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447 
192.168.253.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447 

Tuloksessa ei todellisuudessa muuteta vastaanottajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen, jolloin lähettäjän IP-osoitteet ja portit voidaan piilottaa käyttäjältä. Tätä omiaisuutta ei juurikaan nykyaikana enää käytetä. Tämä on esimerkki ns. dynaamisesta osoitteen käännössä, jolla mahdollistetaan asikkaiden (työasemien) käyttäminen yksityisistä (internet) osoitteista. Tarvittaessa voidaan tehdä ns. staattinen osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää internet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös temiä portforwarding.

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja Muutettu | Muutettu Lähettäjä | Muutettu Vastaanottaja |
|---|---|---|---|
0.0.0.0 : 0 | 03.130.183.2 : 00 | 0.0.0.0 : 0 | 192.168.253.10 : 8080 | 
0.0.0.0 : 0 | 03.130.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447

Edellisenä esimerkissä sisäverkon koneessa `192.168.253.10` on asennettu web-palvelin, joka käyttää http-porttia TCP-porttia `8080` ja https-porttia vakioporttia `447`. Merkintä `0.0.0.0` tarkoittaa mitä tahansa IP-osoitetta. Samoin portti `0` tarkoittaa mitä tahansa porttia. Merkintä `255.255.255.255` taas tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että A-luokan osoitesarja `127.0.0.0/8` on tarkoitettu tietokoneen sisäiseen käyttöön, vaikka sitä käytetään vain **loopback**-osoitetta `127.0.0.1`
