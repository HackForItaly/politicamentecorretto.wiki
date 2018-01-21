# Intro

L'anagrafica di base di unapromessa è basata sui dati di [everypolitician](http://docs.everypolitician.org/) sulla XVII legislatura, che a sua volta è basato grandemente sui dati di [wikidata](wikidata). 

Qui la estenderemo per casi come questi:

- una/o candidata/o che non è un politica/o della XVII legislatura, ma è presente in wikidata;
- una/o candidata/o che che non è un politica/o della XVII legislatura, che non è presente in wikidata;
- una/o candidata/o che è un politica/o della XVII legislatura, ma non è presente in wikidata.

# Perché lavorare all'arricchimento della anagrafica

Perché grazie ai dati anagrafici, verranno automaticamente arricchite le **schede** con elementi ad esempio come la **foto del candidata/o**.

![immagine](https://user-images.githubusercontent.com/30607/35195393-074dfdca-fec3-11e7-9cf9-d41f4b6a6f70.png)


# Come lavorare nell'arricchimento della anagrafica

Di base la redazione dovrà aggiungere il campo `unapromessaID` seguito dall'ID di "unapromessa" (presente nel [foglio "unapromessa"](https://docs.google.com/spreadsheets/d/1wh1CwYz75oBON2RXwGqcCDmKTh3NK85dmHu3SxrR9KY/edit#gid=249352183)) alle varie issue,  nella seconda colonna. Così come sotto.

![immagine](https://user-images.githubusercontent.com/30607/35195473-3ff19eec-fec4-11e7-851e-5ff47b9e8612.png)

Se il candidato non è presente nell'anagrafica del **foglio "unapromessa"**, o se mancano info su foto, account twitter, ecc., dovrà seguire uno casi di sotto.

## CASO 1 - candidata/o non della XVII legislatura, ma presente in wikidata

La redazione dovrà per prima cosa aprirà il [foglio "unapromessa"](https://docs.google.com/spreadsheets/d/1wh1CwYz75oBON2RXwGqcCDmKTh3NK85dmHu3SxrR9KY/edit#gid=249352183) e verificherà se il/la candidato/a è già anagrafica.

Verificato che non c'è lo cerca su [wikidata](wikidata), trova la sua scheda si appunta l'ID.

Poi segue questi passi

- scorre il  [foglio "unapromessa"](https://docs.google.com/spreadsheets/d/1wh1CwYz75oBON2RXwGqcCDmKTh3NK85dmHu3SxrR9KY/edit#gid=249352183) verso il basso alla ricerca delle prime righe vuote
- inserisce neolla colonna `wikidata` l'ID wikidata.

Inserndo ad esempio `Q505455` (è stato scelto volutamente non un politico), verranno poi compilati (se presenti) anche i campi con nome, account twitter e immagine.

![immagine](https://user-images.githubusercontent.com/30607/35195564-b6da7eb0-fec5-11e7-8373-6546c56a90e3.png)

**NOTARE BENE**: se su wikidata non sono presenti account twitter o un'immagine, inserire "a mano" l'account twitter (senza il carattere `@`) e l'URL a una foto.

## Caso 2 - candidata/o non della XVII legislatura, non presente in wikidata

Si scorre il  [foglio "unapromessa"](https://docs.google.com/spreadsheets/d/1wh1CwYz75oBON2RXwGqcCDmKTh3NK85dmHu3SxrR9KY/edit#gid=249352183) verso il basso alla ricerca delle prime righe vuote.

E poi:

- inserire Cognome e nome nel campo `nome`;
- inserire "a mano" l'account twitter (senza il carattere `@`) nel campo `twitter`;
- inserire "a mano" l'URL a una foto nel campo `immagine`;
- non si inserisce alcun ID, è già presente nella colonna `unapromessaID`.

## Caso 3 - candidata/o della XVII legislatura, ma senza info su foto e account twitter

Si scorre il  [foglio "unapromessa"](https://docs.google.com/spreadsheets/d/1wh1CwYz75oBON2RXwGqcCDmKTh3NK85dmHu3SxrR9KY/edit#gid=249352183) e si individua la riga della candidata/o e poi:

- inserire "a mano" l'account twitter (senza il carattere `@`) nel campo `twitter`;
- inserire "a mano" l'URL a una foto nel campo `immagine`;
- non si inserisce alcun ID, è già presente nella colonna `unapromessaID`.