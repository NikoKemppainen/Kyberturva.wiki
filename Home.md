# WMWare-verkko

VmWare NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:

![Luokan Dns palvelin](https://github.com/NikoKemppainen/Kyberturva/assets/122267879/68f91f94-e565-4875-987a-e01a1e91dd2b)

## DNS-pavelimet
DNS-palvelimen tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käytäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www-raseko.fi- koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWarenDNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee rasekon Internet-operaattorin DNS-palvelimelle.