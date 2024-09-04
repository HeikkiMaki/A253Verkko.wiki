# TCP/IP-verko

Nykyisin lähes kaikki tietoverkot toimivat **TCP/IP**-protokollan varassa. Se on lyhenne sanoista **Transmission Control Protocol / Internet Protocol**. Liikenne internetissä liikkuu IP-osoitteen perusteella. Käyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneidein nimiä. Yleensä nimi selviää hakukonetta kuten Googlea tai Bingiä käyttämällä. **DNS-palvelu (Domain Name Service)** vaihtaa nimen sitä vastaavaksi IP-osoitteeksi.


## IP-osoitteet 
Nykyisin käytetään rinnan kahta erillaista IP-osoitejärjestelmää **IPv6** ja **IPv4**. IPv6 on uudempi standardi, jossa osoitteen pituus 128 bitti', josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asnetaja määrittelee koneelle. Sen lisäksi määritellään ns. **verkkopeite** eli **maski**, joka kertoo, mitkä bititi osoitteesta kuuluvat verkon osoitteeseen ja miktä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillainen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Acces Control).   

## Luokan A253 koneen asetukset 
`ipconfig /all`-komennolla katsottuna koneen verkkoasetukset ovat seuraavat:

```shell 
Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter #2
   Physical Address. . . . . . . . . : 84-A9-3E-8C-21-1A
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::cfaa:7e74:e1b8:bb80%11(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.117(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Sunday, 18 August 2024 23.31.26
   Lease Expires . . . . . . . . . . : Monday, 26 August 2024 23.31.25
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 411347262
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E1-42-DF-84-A9-3E-8C-21-1A
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

Näiden tietojen perusteella saadaan piirrettyä kaaviokuva luokan verkosta:

![Luokan Verkko](https://github.com/user-attachments/assets/ca828bd8-d1da-4ccc-b9be-396805c57ae3)

## IPv4-osoitteet
IPv4 osoitteessa on 32 bittiä. Osoite koostuu koneosasta (host) ja verkko-osasta (network). Teoriassa verkko-osassa voi olla 1-31 bittiä, mutta käytänössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan **luokallisista** (class based) osoitteista. Reitittimissä ja operaattoreiden asiakasverkoissa käytetään yleensä luokattomia (Classless Inter Domain Routing) osotteita, joissa maski määritellään tarpeen mukaan. 
 

## Luokalliset IP-osoitteet 
| Luokka | Bittimaski | Desimaalimaski | Osoitealue | Osoitteita / verkko |
|---|---|---|---|---|
A | /8 | 255.0.0.0 | 0.0.0.0 - 127.255.255.255 |16milj.
B | /16 | 255.255.0.0 | 128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 - 223.255.255.255 | 256

Näiden lisäksi on myös D- ja E- luokka. Ne eivät kuitenkaan ota kantaa verkkobittien määrään. D-luokka on ryhmäosoitteita varten (multicast group). Osoitteen alkuosa (ensimmäinen oktetti) on välillä 224 - 239. E-luokka (Experimental), johon loput osoitteet kuuluvat, on tarkoitettu tilapäiseen käyttöön, kun kehitetään uusia protokollia.  

### Luokattomat osoitteet
Luokallisia osoitteita käytettäessä konemäärät ovat joko liian suuria tai liian pieniä. Suuret osoitesarjat (A- ja B- luokat) voidaan jakaa pienempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting).

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi

Alkuperäräinen A-luokka `10.0.0.0/8` 16 miljoonaa konetta. Desimaalimaski on 255.0.0.0 (255 on binäärilukuna 11111111 eli 8 kpl. 1-bittejä)

Jaetaan verkko kahtia lisäämällä maskiin 1 bitti `10.0.0.0//9` ja uusi desimaalimaski on `255.128.0.0`

`11111111 00000000 00000000 00000000` on 8 bitin maski ja desimaaaesityksenä 255.0.0.0 `
`11111111 1000000 00000000 00000000` on 9 bitin maski ja se desimaalimaskina 255.128.0.0`

> :bulb: Oktetti (octet) tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla myös lyhyempi tai pidempi. Oktetto, jossa kaiki biti ovat 1-bittejä on desimaalilukuna 255. jos kaikki biti ovat 0:a desimaaliarvo on 0.

| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7 | 2<sup>6 | 2<sup>5 | 2<sup>4 |2<sup>3 |2<sup>2 |2<sup>1 |2<sup>0 
Desimaaliluku | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittikuvio | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1 |

Tämän jälkeen tulot lasketaan yhteensä `128 + 16 + 1=145`

Peitteessä 1-bittien ketjun pitää olla katkeamaton. Jos siinä on 0-bittejä 1 bittien välissä, peite on virheelinen. Viimeinen oktetti ei koskaa voi olla pariton eli ensimmäinen 0:n jälkeen saa tulla vain 0-bittejä.  


| Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
2:n potenssi | 2<sup>7 | 2<sup>6 | 2<sup>5 | 2<sup>4 |2<sup>3 |2<sup>2 |2<sup>1 |2<sup>0 
Peitteen arvo | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittimaski | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |

Sallitut okteti ovat
* 128
* 192 
* 224 
* 240
* 248
* 252

Lisäksi muissa kuin viimeissä oktetissa voi käyttää 254 ja 255 arvoja.

# Julkiset ja yksityiset osoitteet
Internetissä tapahtuvassa liikenteessä IP-osoite on ostettava ja rekisteröitävä organisaatiolle. Julkisesti näkyvillä palvelimilla ja organisaation Internettiin yhdistävällä reitittimellä pitää olla tällainen julkinen (public) osoite. Organisaatioiden sisäisissä verkoissa sen sijaa käytetään **yksityisiä (private)** osoitteita, joita kukaan ei omista. Nämä osoittee muutetaan Internettiin suuntautuvassa liikenteessä julkisiksi osoitteiksi **osoitteenkääntöpalvelun (NAT, Network Address Translation)** avulla. Yksityisiä osoitteita kutsutaan myös Intranet-osoitteiksi. Käytettävissä olevat yksityisosoitteet ilmenevät seuraavasta taulukosta:


#Looginen ja fyysinen osoite
Kun tietokone haluaa lähettää dataa toiselle tietokoneelle, se selvittää ensin ovatko IP-osoitteet samassa verkossa vai eri verkoissa.

#Lähettäjä ja vastaanottaja eri verkoissa
1.Verrataan omaa IP-osoitetta `192.168.253.100` ja maskia `/24` toisen koneen IP-osoitteeseen `140.82.121.3` ja omaan maskiin `/24`
2.Jos tulos ei ole sama, vastaanottaja on toisessa verkossa ja paketti pitää lähettää lähimmälle reitittimelle eli ns. oletysyhdyskäytävälle.
Katsotaan omista asetuksista, mikä on tämän reitittimen IP-osoite `192.168.253.1`
Kysytään ARP-kyselyllä reitittimen fyysinen osoite
Lähetetään paketti reitittimen ilmoittamaan fyysiseen osoitteeseen `c8-cb-b8-de-6b-00.`

# Lähettäjä ja vastaanottaja eri verkoissa
1. Verrataan omaa IP-osoitetta `192.168.253.100`ja maskia `/24` toisen koneen IP-osoitteeseen `140.82.121.3` ja omaan maskiin `/24`
2. Jos tulos ei ole sama, vastaanottaja on toisessa verkossa ja paketti pitää lähettää lähimmälle reitittimelle eli ns. oletysyhdyskäytävälle.
3. Katsotaan omista asetuksista, mikä on tämän reitittimen IP-osoite `192.168.253.1`
4. Kysytään ARP-kyselyllä reitittimen fyysinen osoite
5. Lähetetään paketti reitittimen ilmoittamaan fyysiseen osoitteeseen `c8-cb-b8-de-6b-00`.


ARP-kyselyiden vastaukset tallennetaan tietokoneen ARP-välimuistiin (ARP Cache) Windows-koneissa tietoa pidetään välimuistuissa 4 minuuttia. Aktiivilaitteiden ARP-välimuisteissa yleensä puoli tuntia. Arp-välimuistin sisällön saa näkyviin komenolla `arp -a`

```shell
 Interface: 192.168.253.117 --- 0xc
  Internet Address      Physical Address      Type
  192.168.253.1         c8-cb-b8-de-6b-00     dynamic
  192.168.253.100       9c-7b-ef-43-c9-13     dynamic
  192.168.253.101       84-a9-3e-8c-21-1b     dynamic
  192.168.253.102       84-a9-3e-8c-24-89     dynamic
  192.168.253.103       84-a9-3e-8c-24-c1     dynamic
  192.168.253.104       84-a9-3e-8c-24-92     dynamic
  192.168.253.105       84-a9-3e-8c-24-9b     dynamic
  192.168.253.106       84-a9-3e-8c-21-16     dynamic
  192.168.253.107       84-a9-3e-8c-24-40     dynamic
  192.168.253.108       84-a9-3e-8c-24-26     dynamic
  192.168.253.109       84-a9-3e-8c-1f-61     dynamic
  192.168.253.110       84-a9-3e-8c-24-70     dynamic
  192.168.253.111       84-a9-3e-8c-24-95     dynamic
  192.168.253.113       84-a9-3e-8c-1f-9e     dynamic
  192.168.253.114       84-a9-3e-8c-24-8c     dynamic
  192.168.253.115       84-a9-3e-8c-24-94     dynamic
  192.168.253.118       84-a9-3e-8c-24-63     dynamic
  192.168.253.119       84-a9-3e-8c-24-42     dynamic
  192.168.253.120       84-a9-3e-8c-1e-2a     dynamic
  192.168.253.255       ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

Interface: 172.17.96.1 --- 0x13
  Internet Address      Physical Address      Type
  172.17.111.255        ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static
```
`ff-ff-ff-ff-ff-ff` MAC-osoitteessa kaikki 48 bittiä ovat 1-bittejä. Tämä merkintä tarkoittaa kaikkia koneita. Sitä käytetään lähetettäessä levitysviestejä (broadcast). MAC-osoitteissa käytetään heksadesimaalunumeroita. 8 1-bittiä on heksadesimaalimuodossa `ff`.'¨

| Binääriluku | Desimaaliluku | Heksadesimaaliluku |
|---|---|---|
`00000000` | 0 | 0
`00000001` | 1 | 1
`00000010` | 2 | 2
`00000011` | 3 | 3
`00001010` | 10 | A
`00001011` | 11 | B
`00001110` | 12 | C
`00001111` | 15 | F 
`00011111` | 31 | 1F
`00101111 | 47 | 2F
`11110000` | 240 | F0
`11111111` | 255 | FF

> :bulb: Lukujärjestelmät mahdollistavat bittikuvioiden esitteämisen lyhyemmässä muodossa. Binääriluvut kantaluku 2, numerot 1 ja 0. Desimaaliluvut kantaluku 10, numerot 0-9, heksadesimaaliluvut kantaluku 16, numerot 0 - F. `0101`<sub>b</sub> desimaalilukuna on 2<sub>x</sub> + 2<sup>2</sup> = 5. Kymmenjärjestelmässä lasketaan aivan samalla tavalla, esim luku `123` on 3 x 10<sup>0</sup> + 2 10<sup>1</sup> + 1 10<sup>100</sup> eli 3 + 20 + 100. `10` <sub>x</sub> on desimaalilukuna 0 x 162<sup>0</sup> + 1 x 16 <sup>1</sup> = 16. 3C <sub>x</sub> -> 12 x 16<sup>1</sup> =  12 + 48 = 60

### MAC-osoite
MAC-osoite (Media Acces Control) On Ethernet- ja langattomien verkkojen 48 bitin mittainen fyysinen osoite. 24 ensimmäistä bittiä kertovat verkkokortin valmistajan ja loput ovat kortin juoksevaa sarjanumeroa. Lähiverkossa ei koskaa saa olla kahta samaa MAC-osoitetta käyttävää laitetta! 