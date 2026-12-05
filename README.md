# Friskura · dati per GAIA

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
