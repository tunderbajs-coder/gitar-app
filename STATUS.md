# gitar-app – status

**Hva:** Nettapp for mobilen som hører gitaren via mikrofonen, finner akkorder og toneart, lærer progresjonen din og komper deg (bass/trommer), med improvisasjonscoach.

**Publisering:** GitHub Pages (https kreves for mikrofon på mobil).
Adresse: https://tunderbajs-coder.github.io/gitar-app/

## Retning (16. des)
Hovedsporet er nå **Bandrommet** (`/band/`): et lyttende band for rock, hardrock/metal og akustisk Beatles-pop.
Oppsett: Yamaha THR-II (THR Remote-appen) via USB til PC, Chrome. THR er class compliant lydkort (2 inn/2 ut), så appen får rent gitarsignal og spiller band/harmonier ut gjennom forsterkeren. THR har ingen innebygd looper.
Mobil + Bluetooth til THR = enklere variant (looper/komp, ikke live harmonier).

## Gjort
- Bandrommet v0.3 (16. des): ekte trommesamples (Pearl Master Studio, CC BY 3.0) med åpen hihat, ride (metal), tom-fill; plate-romklang (EMT 140, CC BY) og kompressor/limiter på miksen; fyldigere bass (sub + drive); el-piano (FM) for akustisk og varm pad for rock/metal; harmonizer med lead-gitarlyd (drive, kabinett, delay, romklang) eller myk lyd, og lavere forsinkelse (nyeste lyd analyseres, sikker tone brukes med en gang). Kreditering i `band/samples/CREDITS.md`.
- Bandrommet v0.2 (16. des, prototype med all hovedfunksjonalitet): kanalvalg (begge/V/H) + klippvarsel; akkordanalyse av loopen (overtonebevisste akkordmaler, dur/moll/5/7/m7/maj7/sus4/dim, Viterbi-glatting) med toneart, trinn og ★ for lånte akkorder; rett akkord ved å klikke ("*Em" = resten av takten); bass og keys som følger akkordene per stil; fill/crash; dynamikk (trommer følger hvor hardt du spiller); harmonizer (syntetisk stemme: ters over, sekst under, akkordtone, ters+kvint, kvint, oktav) som følger toneart/akkord; opptak av hele jammen (webm); «Bare trommer» beholder loopen. Testet hodeløst: G-D-Em-C, Am-F-C-G og E5-G5-A5-C5 gjenkjennes riktig inkl. toneart. Ikke testet med ekte gitar ennå.
- Bandrommet v0.1 (`band/index.html`): velg inngang/utgang (velger THR automatisk), tempo + tapp tempo, 1/2/4/8 takter, stil (akustisk/rock/metal), én takt inntelling, innspilling av loop synket til trommer, avspilling, bare trommer, forsinkelseskompensasjon, mellomrom = start/stopp. Testet i hodeløs Chrome med falsk mikrofon – ikke testet med ekte gitar/THR ennå.
- Økt 0: index.html med «Hei» + mikrofontest (lydmåler). Lastet opp til GitHub, Pages slått på. Mangler: bekreftet test på mobil.

## Neste steg
- ✅ THR via USB gir signal (16. des). **Neste: spill inn første loop og finn riktig forsinkelse** på `https://tunderbajs-coder.github.io/gitar-app/band/`: velg THR inn/ut, spill inn 4 takter, juster forsinkelse til loop og trommer sitter.
- Test v0.2 med THR: akkordgjenkjenning på ekte gitar, harmonizer-forsinkelse og -lyd.
- Senere finpuss: bedre gitarlyd, ekte trommesamples, harmonizer som tonehøydeforskyver din egen gitar/sang, overdub, flere deler (vers/refreng), styring med gitaren, WAV-eksport.
- Økt 0 (fullføre): åpne siden på iPhone og bekreft at mikrofontesten virker.
- Økt 1: 12 tonesøyler (chroma) som lyser opp live når du spiller.

## Plan
0. Oppsett og «hei» på mobilen
1. Appen hører deg (chroma-søyler)
2. Akkordgjenkjenning (dur, moll, 7, sus, dim)
3. Toneart og funksjonsanalyse (trinn, lånte akkorder, sekundærdominanter)
4. Appen lærer progresjonen (tempo, loop over 2–4 runder)
5. Komp (bass + trommer, stilvalg)
6. Improvisasjonscoach (akkordtoner / spenninger / skurr + tips)
7. Finpuss (ikon, fullskjerm, lagring)
Senere: reharmonisering, Tonnetz-kart, Quest-versjon

## Kjente problemer / notater
- v0.3 låt «veldig stygt» (16. des). Testet med syntetisk gitar: harmonizeren (med ny drive-lyd) trigget på akkorder (85 av 90 målinger). Fikset i v0.3.1: krever sterk periodisitet + at energien ligger på overtonene til én grunntone, ignorerer < 95 Hz, av under innspilling. Myk lyd er standard, mildere drive.
- Innspilt gitarlyd låter «stygg» (16. des). Mistanke: THR sender 2 kanaler over USB (trolig prosessert + tørr/DI), og appen blander dem til mono; ev. klipping med +20 dB. Tiltak v0.2: velg kanal (L/R/begge), klippvarsel.
- THR30II via USB på Windows: inngangen gir 0 % med format 48000 Hz. Løsning: Windows Lyd → Inndata → THR30II → Format **2 kanaler, 16 biter, 44100 Hz (CD-kvalitet)**. Signalet er svakt; «Forsterk inngang» +20 dB gir ca. −11 dB ved anslag (bra). Hodetelefoner i THR fungerer med USB tilkoblet.
- Bruk hodetelefoner med ledning (Bluetooth gir forsinkelse, høyttaler lekker inn i mikrofonen).
- Mobil: iPhone (Safari). Lyd må startes med et trykk på skjermen.
- Lyd ut: har Bluetooth-propper og headset. Test uten propper i økt 1–4: når Bluetooth-propper er koblet til, kan iOS bytte til proppenes mikrofon, som er dårlig for gitar.
- Økt 5: Bluetooth har forsinkelse. Plan: kalibreringssteg som måler forsinkelsen og forskyver kompet. Alternativt kablet headset/adapter.
