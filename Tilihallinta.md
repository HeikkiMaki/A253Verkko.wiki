# AGLP-sääntö
Suuremmissa organisaatioissa on paljon käyttäjiä, jolloin kannataa miettiä, miten on järkevää jakaa käyttöoikeuksia. Käyttäjätilejä (user account) voidaan luoda sekä konekohtaisesti (local account) että organisaatiotasolla käyttäen hyväksi hakemistopalvelimia (directory server). Windows-maailmassa hakemistopalvelimina toimivat toimialueen hallintopalvelime (Domain Controller) jossa on Active Direcotry-ohjelmisto.**AGLP**-sääntö (Account to Global groups then Permission) on suositus siitä, miten käyttäjätunnukset ja ryhmät kannattaa luoda:

1. Luodaan käyttäjätunnus ja tehdään siihen liittyvät kirjautumisasetukset
2. Liitetään käyttäjätunnus AD:n käyttäjäryhmiin. Kaikki tunnukset kuuluvat `Domain Users`-ryhmään
3. Paikallisissa työasemiin ja palvelimiin luodaan käyttäjäryhmiä, joiden jäseniksi lisätään AD:ssa luotuja ryhmiä 
4. Käyttöoikedet annetaan paikallisille ryhmille. 
