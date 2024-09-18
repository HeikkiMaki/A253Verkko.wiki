# Verkon vianhaku
Käyttöjärjestelmä tarjoaa verkon toiminnan selvittämiseen ja vianhakuun valmiit perustyökalut. Ne ovat pääosin komentopohjaisia. 

| Ohjelma | Käyttötarkoitus |
|---|---|
PING (Packet Internet Groper) | Lähettää yhteyden testauspaketin kohdejärjestelmälle
NSLOOKUP | Lähettää kyselyitä DNS-palvelimille
NETSTAT | Selvittää yhteyksien tilan ja kuuntelussa olevat palvelinportit
IPCONFIG (Windows) IFCONFIG (Linux) | Koneen IP-asetukset
TRACERT | Reitityksen selvittämiseen oman ja kohdejärjestelmän välillä
ROUTE | Oman koneen reititystaulun tutkiminen ja muokkaus
ARP | IP-MAC-osoiteparien selvittäminen

## PING
Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää ICMP Echo Request -viestinä testipaketin vastaanottajalle. Vastaanottaja lähettää (jos haluaa) paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon peruspalvelut.

`ping www.raseko.fi` selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan IP-osoite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä NSLOOKUP-komentoa.
`ping 10.66.0.2` selvittää muodostuuko yhteys tiettyyn IP-osoitteeseen. Pääsääntönä palomuureissa on se, että palvelimet vastaavat ICMP Echo -viestiehin ja työaseman eivät.

`ping /?` näyttää komennon syntaksin ja käytettävissä olevat parametrit.

```
Usage: ping [-t] [-a] [-n count] [-l size] [-f] [-i TTL] [-v TOS]
            [-r count] [-s count] [[-j host-list] | [-k host-list]]
            [-w timeout] [-R] [-S srcaddr] [-c compartment] [-p]
            [-4] [-6] target_name

Options:
    -t             Ping the specified host until stopped.
                   To see statistics and continue - type Control-Break;
                   To stop - type Control-C.
    -a             Resolve addresses to hostnames.
    -n count       Number of echo requests to send.
    -l size        Send buffer size.
    -f             Set Don't Fragment flag in packet (IPv4-only).
    -i TTL         Time To Live.
    -v TOS         Type Of Service (IPv4-only. This setting has been deprecated
                   and has no effect on the type of service field in the IP
```

Hakasulut `[ ]` tarkoittavat valinnaisia (options) parametriä. 

 ## NSLOOKUP
Työkalu on tarkoittetu nimenselvitysongelmien hakemiseen. Komenolla on suora ja interaktiivinen tila.
`nslookup www.raseko.fi` selvittää oletusnimipalvelimelta, mitä IP-osoitteita kohdejärjestelmä käyttää.
`nslookup` käynnistää interaktiivisen tilan, jossa voi kysyä useamman koneen tietoja tai hakea muita kuin osoitetietuita DNS-palvelimelta. Interaktiivisesta tilasta poistutaan `exit`-komennolla.

Komennon ohjaan saa näkyville interaktiivisessa tilassa komennolla `help`. Ohjeen alku näyttää seuraavalta:
```
C:\Users\makiheikki>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> help
Commands:   (identifiers are shown in uppercase, [] means optional)
NAME            - print info about the host/domain NAME using default server
NAME1 NAME2     - as above, but use NAME2 as server
help or ?       - print info on common commands
set OPTION      - set an option
    all                 - print options, current server and host
    [no]debug           - print debugging information
    [no]d2              - print exhaustive debugging information
    [no]defname         - append domain name to each query
    [no]recurse         - ask for recursive answer to query
    [no]search          - use domain search list
    [no]vc              - always use a virtual circuit
    domain=NAME         - set default domain name to NAME
    srchlist=N1[/N2/.../N6] - set domain to N1 and search list to N1,N2, etc.
    root=NAME           - set root server to NAME
    retry=X             - set number of retries to X
    timeout=X           - set initial time-out interval to X seconds
```
`nslookup www.raseko.fi 8.8.8.8` komenolla kysytään rasekon web-palvelimen tietoja Googlen DNS-palvelimelta `8.8.8.8`. 

![DNS-forward drawio](https://github.com/user-attachments/assets/7d53d05c-1df3-46a2-8f5f-4a5d36e0cb71)

Koneen asetuksista on määritelty käytettävissä olevat DNS-palvelimet. Yleensä ne ovat AD-intergroidut oman lähiverkon / DNS-palvelimet. Niiden tehtävänä on vastata oman organisaation koneita kosekiviin kyselyihin. Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman operaatorin DNS-palvelimille. Niiden välimuistista tieot löytyy suurella todennäköysyydellä. Jos tietoa ei saada kysytään osoitetta juuritason palvelimilta. 