Deze repo managed de volgende websites voor de GSR: 

* gentsestudentenraad.be 
* stura.ugent.be
* stuart.ugent.be
* fris.ugent.be
* stuveco.ugent.be
* sturec.ugent.be
* stubio.ugent.be
* ppsr.ugent.be
* stuff.ugent.be
* bsr.ugent.be 
* stugg.ugent.be 
* swop.ugent.be

GSR managed ook studium en cultour.be maar dit kan veranderen en is out of scope voor deze repo

## Oude site
De oude site werkt via een docker-compose file en spawned een nieuwe docker container voor elke FSR website. Het is geschreven in django (denkik) en super verouderd, het admin paneel is een ramp en daarom hebben we de nieuwe site gestart.

## Nieuwe site
Geschreven in sveltekit (momenteel svelte 4), is 1 docker container en 1 database voor alle sites.

Heeft een goed admin paneel dat makkelijk bruikbaar is