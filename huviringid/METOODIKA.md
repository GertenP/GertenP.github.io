# Huviringide kaart – metoodika

Seis 28.12.2026

Kaart näitab Eesti regulaarseid huviringe KOV-ide ja maakondade kaupa. Sinna on koondatud nii huviharidus (EHIS-es registreeritud õppekavad) kui ka huvitegevus (koolide, lasteaedade, kultuurimajade, noortekeskuste, seltside ja spordiklubide ringid).

## Mida kaardistame

- **Regulaarsed ringid.** Ringiks loeme püsiva rühma, mis kohtub regulaarselt. Ka kord kuus kohtuv rühm sobib. Laagreid, töötubasid, üritusi ja võistlusi ei kaardista.
- **Kõik vanused**, lasteaiast täiskasvanuteni.
- **Kõik ringid, olenemata avatusest:** nii kõigile avatud kui ka ainult oma õpilastele mõeldud ringid.
- **Kuus valdkonda:** LTT (loodus, tehnika, teadus), muusika, kunst, sport, tants, üldkultuur.
- **Hooaeg 2026/2027.** Vanemaid nimekirju kaardile ei pane. Kui leht on praegune, aga hooaeg pole märgitud, läheb ring kaardile märkega „dateerimata“.

## Kuidas toimumist kontrollime

Iga KOV-i kõik teadaolevad pakkujad vaadatakse läbi. Ring loetakse **toimuvaks**, kui see on kirjas pakkuja kodulehel, tunniplaanis, rühmade nimekirjas või muus ajakohases allikas.

Registrikirje üksi ei tõenda, et ring toimub. Need ringid on kaardil eraldi märkega:

- **EHIS-e õppekava**, mille toimumise kohta infot ei leidnud: „EHIS-es on õppekava registreeritud, kuid ringi toimumise infot ei leidnud“.
- **ARNO või KOV-i huviringide registri kirje** (näiteks huviregister.ee või huviring.ee), mida kodulehelt kinnitada ei saanud: „<register>-is on ring kirjas, kuid ringi toimumise infot ei leidnud“.

Spordiklubide andmed tulevad **Eesti Spordiregistrist**. Kaardile lähevad klubid, mille andmed on aastast 2026 ja kus on vähemalt üks harrastaja. Iga klubi iga spordiala on kaardil eraldi real. Spordiliite, jõusaaliteenust ja ühe isiku ettevõtteid ei kaardista.

## Allikad

1. Pakkujate kodulehed, tunniplaanid, ringide ja rühmade nimekirjad. Need võivad olla ka pildi, PDF-i või muu dokumendina.
2. ARNO ja KOV-ide huviringide registrid.
3. EHIS (huvikoolide õppekavad).
4. Eesti Spordiregister.
5. KOV-ide kultuuri-, noorsootöö- ja seltside lehed.

## Kuidas andmed kogutakse

Andmed on kogutud tehisintellekti (Claude) agentide ja brauseripõhise kontrolli abil. Inimene vaatab tulemused üle. Tööd tehakse maakonna kaupa.

### 1. Lähtenimekiri

- EHIS-est võetakse KOV-i üldhariduskoolid, lasteaiad, kutsekoolid ja huvikoolid koos huvikoolide registreeritud õppekavadega.
- Nimekirja täiendavad KOV-ide lehtedelt leitud kultuurimajad, noortekeskused, raamatukogud, seltsid ja kollektiivid ning huviring.ee kirjed.
- Iga KOV saab sellest oma sisendnimekirja: pakkujad, nende kodulehed ja senised ringid. Suured linnad jagatakse mitmeks osaks.

### 2. Kontrollimine veebist

Iga KOV-i või linnaosa käib läbi eraldi agent, kes kasutab veebiotsingut ja lehtede lugemist.

- **Pakkujate leheküljed:** agent otsib iga pakkuja kodulehelt alamlehti nagu huviringid, huvitegevus, koolielu, ringid ja tunniplaan. Ta loeb ka seal olevaid PDF-e ja manustatud Google'i dokumente.
- **Kui ringide nimekirja pole**, võib tõendiks olla töötajate lehel olev ametikoht (näiteks „koorijuht“ või „ringijuht (male)“).
- **Huvikooli õppekavad:** iga EHIS-e õppekava kohta märgitakse üks olek:
  - **toimub:** leitud on kodulehe, tunniplaani või erialade lehe kinnitus;
  - **ei leitud:** leht avanes, aga ringi seal pole;
  - **veebiinfot pole.**
- **Muud ringid:** kinnitatud ringid pannakse kirja koos valdkonna, vanuse, avatuse, allika lingi ja hooajaga, kui need on teada.
- **Logi:** iga pakkuja kohta jääb logisse märge, mida vaadati ja mis leiti. Võimalikud märked on:
  - ringid leitud;
  - ringe ei leitud;
  - leht ei avanenud;
  - kodulehte pole;
  - vajab brauserit.

### 3. Brauseriga ülekontroll

Osa infot ei saa tavalise lehelaadimisega kätte. Need allikad avatakse päris brauseris ja loetakse läbi:

- JavaScriptiga laaditavad tabelid, vahelehed ja akordionid;
- pildina avaldatud ringide nimekirjad ja plakatid, mis loetakse visuaalselt;
- Wordi ja Exceli failid ning Google'i tabelid;
- lehed, mis agendile ei avanenud. Sageli on põhjus see, et asutus on kolinud uuele aadressile. Õige aadress leitakse KOV-i lehelt või otsingust.

Lisaks kontrollitakse pisteliselt suuremaid pakkujaid, et kõik ringid oleks kirja pandud ka siis, kui ringide nimed erinevad õppekavade nimedest.

### 4. Registrid

- **ARNO** (KOV-ide haridusteenuste süsteem): avalik huviringide tabel loetakse brauseris tervikuna. ARNO valdkonnad teisendatakse kaardi kuueks valdkonnaks.
- **KOV-ide huviregistrid** (huviregister.ee): loetakse iga pakkuja kõik õpperühmad valitud hooajal.
- **Eesti Spordiregister:**
  - maakonna spordiorganisatsioonide nimekirjast avatakse iga klubi avalik leht;
  - sealt võetakse andmete seisu kuupäev, harrastajate arv, noorte osakaal, treenerite arv ja spordialade jaotus;
  - kaardile lähevad klubid, mille andmed on aastast 2026 ja kus on vähemalt üks harrastaja.

### 5. Andmete koondamine

- Kõik kinnitatud ringid, õppekavade olekud ja registrikirjed koondatakse üheks andmestikuks.
- Kui sama ring on nii registris kui ka kodulehel, jääb alles kodulehe põhjal kinnitatud kirje.
- Kui KOV on läbi kontrollitud, näitab kaart seal ainult kinnitatud ringe ja märkega registrikirjeid. Kinnitamata vanad kirjed jäetakse kaardilt välja.
- Andmestik on kaitstud parooliga.

## Isikuandmed

Kaardil ei ole juhendajate nimesid, telefone ega e-posti aadresse. Kui pakkuja nimi on isikunimi, kasutame neutraalset nimetust.

## Piirangud

- Kaart on nii täpne, kui täpne on avalik info. Ringid, mida veebis ei ole, võivad kaardilt puududa.
- Osa pakkujate lehti ei avanenud või on info ainult pildil. Sellised kohad on KOV-i kaupa märgitud ja neid täiendatakse.
- Asukohad on osaliselt ligikaudsed (KOV-i keskpunkt).

## Katvus

- **Kontrollitud:** Ida-Viru, Lääne-Viru, Järva, Harju (koos Tallinnaga), Jõgeva, Lääne, Rapla, Pärnu, Hiiu, Saare, Viljandi ja Tartu maakond.
- **Töös:** Valga, Võru ja Põlva maakond.

