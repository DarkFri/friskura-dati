# Friskura · cammina all'ombra, pianta dove serve

🥇 **Progetto vincitore del GAIA Appathon 2026** (Catania, 9 dicembre 2026): 1° classificato, premio di 5.000 € · Trinacria Innovation Group (ITS Academy Steve Jobs): Domenico Milone, Francesco Infarinato, Mirko Parisi, Flavio Russo.

![Assegno del 1° premio al GAIA Appathon 2026](img/premio_gaia_appathon_2026.jpg)

Friskura è un navigatore pedonale per il centro storico di Catania che porta all'ombra, e uno strumento che indica al Comune dove piantare alberi e mettere ripari per fare più ombra a più persone.

- Calcola dove cade l'ombra, strada per strada e ogni 15 minuti, dalla posizione del sole, dall'altezza di 4.582 edifici e da 1.056 alberi esistenti.
- Per chi cammina propone fino a tre percorsi: il più breve, uno bilanciato e il più all'ombra.
- Per il Comune indica le strade con tanta gente a piedi e poco riparo nelle ore calde, e simula l'effetto di nuovi alberi: con 50 alberi scelti dal motore i tragitti casa → metro all'ombra alle 13 passano da 1 a 15 su 176; con 50 alberi a caso resta 1.
- Le ombre calcolate sono verificate con le immagini del satellite Sentinel-2.

Tecnologie: Python (GeoPandas, OSMnx, pvlib, DuckDB), MapLibre GL, deck.gl, Apache Superset.

## Il mio ruolo

Ho partecipato all'organizzazione, alla realizzazione e alla verifica del progetto. In particolare ho curato l'interfaccia e la demo (MapLibre GL, deck.gl), la pubblicazione dei dati sulla piattaforma GAIA (Apache Superset) e la preparazione dei dati, e ho contribuito al pitch finale.

---

## I dati in questo repository

Risultati del motore Friskura (Trinacria Innovation Group, GAIA Appathon 2026) per il centro storico di Catania, giorno di riferimento 21 luglio 2026. I file sono in JSON, ognuno è una lista di record, e servono all'importazione in Superset su GAIA.

| File | Righe | Cosa c'è |
|---|---|---|
| `friskura_strade_principali.json` | 432 | Strade in ordine di priorità di intervento, con gli interventi proposti |
| `friskura_strade_priorita.json` | 3.482 | Ogni tratto di strada: passaggi a piedi, sole nelle ore calde, priorità 0–100, interventi |
| `friskura_ombra_ore_13.json` | 3.482 | Quota d'ombra di ogni tratto alle 13 |
| `friskura_confronto_alberi.json` | 16 | Tragitti casa → metro e casa → scuola all'ombra: oggi, con 50 alberi scelti dal motore, con 50 a caso |
| `friskura_alberi.json` | 1.106 | Alberi esistenti (OpenStreetMap) e 50 proposti dal motore |
| `friskura_ore_calde.json` | 12 | Ore all'anno con temperatura percepita di almeno 30 °C, mese per mese |

Le colonne sono spiegate nella guida `LEGGIMI_dati_Friskura.pdf`, nella documentazione del progetto Friskura su GAIA.

## Licenze
- Strade, ombra e alberi: **ODbL 1.0**. Contiene dati © OpenStreetMap contributors. Elaborazione Friskura.
- Confronto alberi e ore calde: **CC BY 4.0**. Il meteo contiene informazioni modificate del Copernicus Climate Change Service (ERA5), via Open-Meteo, e misure METAR dell'Aeronautica Militare.

Nessun file contiene le altezze degli edifici della cartografia regionale CART2000: ci sono solo risultati calcolati.
