---
title: "Egne prosjekter og produkter"
type: "page"
eyebrow: "Egen programvare"
lede: "Jeg bygger produkter som skal brukes, og tekniske verktøy som gjør nye typer programvare mulig."
description: "Egne produkter og teknologiprosjekter fra Andreas Flakstad: Kari, FakturaAPI, Saftlint, Radar-tjenestene, Linje, Kimen, Kvist og VevDB."
---

Her samler jeg produkter og teknologiprosjekter jeg bygger selv eller gjennom Flakstad Software. Arbeid fra ansettelser og oppdrag for andre virksomheter er beskrevet på [Erfaring](/work/).

Prosjektene spenner fra tjenester i drift til utviklerverktøy og åpne teknologiprosjekter. De viser arbeid med produktvalg, datamodeller, integrasjoner, brukeropplevelse, testing og drift. Tjenestene har ulik status: noen brukes aktivt, mens andre lever som åpne databaser eller undersøkelser av et marked.

## Produkter og tjenester

### Kari

[Kari](https://heikari.no/) er en norsk AI-resepsjonist som tar imot telefonsamtaler for bedrifter, svarer på spørsmål og gir ansatte det de trenger for å følge opp. Jeg har bygget og drevet tjenesten siden 2025. Den brukes blant annet av klinikker gjennom en partner, med støtte for timebestilling der systemene tillater det.

Utfordringen ligger i de virkelige samtalene: innringere avbryter, er uklare, skifter tema eller trenger et menneske. Derfor har jeg arbeidet med eksplisitt samtaletilstand, telefoni, sanntidstale, integrasjoner, overlevering og tester som spiller realistiske scenarioer gjennom systemflyten.

### FakturaAPI

[FakturaAPI](https://fakturaapi.no/) er et norsk API for programvare som skal sende fakturaer og kreditnotaer. En plattform kan sende fakturadata som JSON eller et ferdig EHF-dokument, validere det og følge leveringen gjennom API og signerte webhooks. Gratis sandkasse og produksjon er skilt med egne nøkler og egne krav til avsenderen.

Arbeidet omfatter en offentlig norsk API-kontrakt, fakturamodell, EHF/Peppol, leveringsstatus, idempotens og feil som oppstår etter at en HTTP-forespørsel er avsluttet. Målet er å gjøre integrasjonen håndterbar for utviklere og samtidig vise de juridiske og operative grensene rundt fakturering.

### Saftlint

[Saftlint](https://saftlint.no/) er et verktøy for utviklere som lager norske SAF-T Financial-eksporter. Den native kommandolinjen kan kjøres lokalt og i CI uten å sende kundens regnskapsdata ut av miljøet. Nettvalidatoren bruker samme motor. Verktøyet støtter både 1.30 og 1.40, med XSD-validering og egne semantiske kontroller for 1.40.

Jeg har arbeidet med versjonerte regler, presise feilmeldinger, flerfilsutvalg og maskinlesbare resultater. En fil kan være gyldig XML og likevel inneholde brudd i referanser, perioder, summer eller kodeverk som gjør eksporten vanskelig å bruke.

### Linje

[Linje](https://linje.systems/) er et e-post-API for produktutviklere. Det sender transaksjonelle meldinger og tar imot e-post og vedlegg som signerte webhooks. Egne svaradresser kan knytte kundesvar til riktig sak, mens leveringshistorikk, nye forsøk og avspilling gjør feil mulige å undersøke.

Jeg bygget Linje for behov som oppstår i flere av mine egne tjenester: innlogging, varsler og håndtering av svar. Det er også et selvstendig produkt. Arbeidet handler om pålitelig købehandling, idempotens, signaturer og en API-flate som er enkel å integrere i en vanlig applikasjon.

### Kimen

[Kimen](https://kimen.systems/) er et lokalt kryptert hvelv for hemmeligheter og runtime-konfigurasjon. En profil kan gi verdier til en kommando, miljøfil, generert fil eller standard input. Dermed kan konfigurasjonen brukes lokalt og i drift uten at hemmeligheter legges i Git.

Prosjektet springer ut av et praktisk driftsproblem: applikasjoner trenger mange små hemmeligheter og innstillinger, men de skal kunne brukes uten å åpne hele hvelvet for hver prosess. Kimen gir en eksplisitt grense mellom lagring, tilgang og den konfigurasjonen en app faktisk får.

## Offentlige data og overvåking

Disse tjenestene gjør norske offentlige kilder søkbare og følger endringer. De deler tekniske mønstre, men har ulike datakilder, begrensninger og produktstatus. En registrert endring i en kilde er ikke nødvendigvis en hendelse i den fysiske verden.

### Byggeradar

[Byggeradar](https://byggeradar.no/) viser varslede planoppstarter nær et sted eller i en kommune. Brukeren kan søke etter adresse, velge et punkt og en radius, lese kildebelagte plansider og følge et område. Nye observasjoner kan gi e-postvarsel.

Jeg har arbeidet med geografiske søk, plandokumenter, observasjonshistorikk og et varslingsløp som skiller første innlasting fra senere endringer. Kilden gir et tidlig plansignal, men sier ikke at et prosjekt er godkjent eller at bygging vil starte. Tjenesten lever som en enkel offentlig oversikt mens faktisk bruk undersøkes.

### Kraftradar

[Kraftradar](https://kraftradar.no/) samler offentlige data om norske kraftprosjekter, selskaper og områder. Brukeren kan utforske prosjekt- og markedssider og følge prosjekter som er relevante. Tjenesten bevarer kildeobservasjoner og viser endringer i en tidslinje.

Her har jeg arbeidet med å koble flere NVE-kilder til en lesemodell uten å gjøre usikre slutninger om prosjektets fremtid. Overvåking har en eksplisitt baseline, slik at en gammel kildepost ikke fremstår som en ny hendelse når noen begynner å følge den.

### Industriradar

[Industriradar](https://industriradar.no/) er en kildebelagt offentlig database over norske industrianlegg. Den gjør anlegg, operatører, kategorier og geografi søkbare, og bevarer observasjoner fra publiserbare datasett. Brukere kan følge endringer for anlegg eller selskaper.

Arbeidet har blant annet handlet om å skille publiserbare kilder fra data der gjenbruksvilkårene ikke er avklart. En publiseringsregel styrer hva som får vises i sider, søk og metadata. Tjenesten presenteres som anleggsdatabase, ikke som en sikker kilde til tidlige industriprosjekter.

### Mineralradar

[Mineralradar](https://mineralradar.no/) gjør offentlige data fra Direktoratet for mineralforvaltning søkbare: rettigheter, tillatelser, driftskonsesjoner, uttakssteder og høringer. Brukere kan følge selskaper, mineraler, steder og enkeltobjekter med varsler om senere kildeendringer.

Jeg har bygget innhenting, historikk, lesemodeller og en varslingskø der samme hendelse ikke skal sende flere meldinger. Tjenesten rapporterer regulatorisk aktivitet; en rettighet eller tillatelse er ikke bevis på at fysisk arbeid har startet.

### Fiskeriradar

[Fiskeriradar](https://fiskeriradar.no/) gjør data om norsk fiskeflåte lettere å utforske. Den knytter fartøy, rederier, tillatelser, kvoter og fangstkontekst sammen, og viser kildebelagte eierskaps- og tillatelsesendringer.

Fiskeridirektoratets filsett behandles som atomiske generasjoner: publiserte data skal høre til samme fullførte innlasting. Første generasjon er et utgangspunkt, mens senere generasjoner kan gi endringshendelser. Tjenesten drives som en åpen database mens behovet for mer omfattende profesjonelle funksjoner undersøkes.

### Støtteradar

[Støtteradar](https://stotteradar.no/) samler offentlige opplysninger om støtte og finansierte norske bedriftsprosjekter. Brukeren kan utforske tildelinger, prosjekter, bedrifter, støttegivere og ordninger, og følge nye hendelser innen valgte temaer.

Jeg har arbeidet med å bevare kildenes egne identiteter, normalisere organisasjoner og bygge historikk uten å slå sammen ulike ordninger bare fordi de har lignende navn. Varsler bygger på hendelser etter en eksplisitt baseline. Kildenes begrensninger, som manglende beløp per prosjekt, vises tydelig.

### Varemerkeradar

[Varemerkeradar](https://varemerkeradar.no/) tilbyr offentlig varemerkesøk og overvåking av nye norske søknader. Tjenesten rangerer teknisk lignende ordmerker og forklarer signaler som stavemåte, tekst og Nice-klasser. Brukeren kan følge egne navn og få kandidater til vurdering.

Jeg har bygget en forklarbar matchingmotor, synkronisering fra Patentstyrets data, passordløs konto og varsling. En teknisk likhet er ikke en juridisk konfliktvurdering. Tjenesten hjelper brukeren å finne saker som bør undersøkes videre.

## Åpne teknologiprosjekter og arbeidsverktøy

### Kvist

[Kvist](https://kvist-lang.org/) er et statisk typet Lisp-språk som kompilerer via Odin til native programmer. Det utforsker hvordan Lisp-syntaks, makroer og dataorientert programmering kan fungere sammen med konkrete typer, direkte interoperabilitet og eksplisitt minnehåndtering.

Jeg utvikler språket og bruker det i flere av prosjektene over. Det har også en native REPL og lar Kvist- og Odin-kode leve i samme pakke. Erfaringen fra reelle applikasjoner påvirker hvilke språkfunksjoner og biblioteker som trengs.

### VevDB

[VevDB](https://vevdb.com/) er en innebygd database med Datalog-spørringer, transaksjoner og uforanderlige databaseverdier. Applikasjoner kan bruke den i minnet eller med varig lagring uten en separat databaseprosess. Motoren er skrevet i Kvist og kompileres til et native bibliotek.

Prosjektet utforsker en datamodell der historikk og øyeblikksbilder er grunnleggende egenskaper. Det finnes grensesnitt for blant annet C, Clojure og Odin, slik at modellen kan brukes fra forskjellige applikasjonsmiljøer.

### Ro

Ro er et lokalt arbeidsverktøy for oppdrag, oppfølging og informasjon som krever oppmerksomhet. Det gir meg et sted å holde sammen beslutninger, status og videre arbeid på tvers av egne produkter og oppdrag.

Prosjektet bruker Kvist og VevDB i den portable kjernen og har et native grensesnitt på macOS. Det er et eksempel på hvordan språk, database og arbeidsflyt kan prøves sammen i daglig bruk, med konkrete behov som styrer utviklingen.

### Olive

[Olive](https://github.com/flakstad/olive) utforsker en mer interaktiv utviklingsflyt for Odin. Målet er å forkorte veien fra kodeendring til å se resultatet i et kjørende program. Arbeidet bygger på erfaringen av å utvikle native programvare der rask tilbakemelding betyr mye for både utforming og feilretting.

### pbt

[pbt](https://github.com/flakstad/pbt) er et bibliotek for egenskapsbasert testing. I stedet for bare å velge noen få eksempler kan en test beskrive en regel som skal holde for mange genererte input. Denne typen testing er nyttig når datamodeller, parserer og tilstandsoverganger har flere kombinasjoner enn håndskrevne eksempler dekker.

### statecharts

[statecharts](https://github.com/flakstad/statecharts) modellerer tilstand og overganger eksplisitt. Det gjør kompleks oppførsel lettere å lese, prøve og endre. Slike modeller er særlig relevante når en løsning skal håndtere avbrudd, feil og flere mulige veier videre, slik som i samtalesystemer og arbeidsflyter.

<p class="page-actions"><a href="/consulting/">Vil dere diskutere et programvareprosjekt? →</a></p>
