# KI-basert klassifisering av lungelyder

Dette prosjektet undersøker om en enkel maskinlæringsmodell kan skille mellom normale og unormale lungelyder ved hjelp av MFCC-egenskaper fra lydopptak.

Prosjektet er laget som en teknisk demonstrasjon og er **ikke et medisinsk diagnostisk system**.

## Problemstilling

> Kan en enkel maskinlæringsmodell skille mellom normale og unormale lungelyder ved hjelp av MFCC-egenskaper?

## Datasett

Prosjektet bruker lungelyddelen av **HLS-CMDS: Heart and Lung Sounds Dataset Recorded from a Clinical Manikin using Digital Stethoscope**.

- 50 lungelydopptak
- 12 normale og 38 unormale opptak
- 15 sekunder per opptak
- Opptak fra en klinisk simulator, ikke ekte pasienter
- Unormale lyder: pleural rub, rhonchi, wheezing, fine crackles og coarse crackles

Datasettet er publisert under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) og må lastes ned fra den [offisielle siden hos UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/1202/hls-cmds%3A%2Bheart%2Band%2Blung%2Bsounds%2Bdataset%2Brecorded%2Bfrom%2Ba%2Bclinical%2Bmanikin%2Busing%2Bdigital%2Bstethoscope).

Datasettet er ikke inkludert i dette repositoriet.

### Sitering av datasettet

Torabi, Y., Shirani, S., & Reilly, J. (2025). *HLS-CMDS: Heart and Lung Sounds Dataset Recorded from a Clinical Manikin using Digital Stethoscope*. UCI Machine Learning Repository. https://doi.org/10.1109/IEEEDATA.2025.3566012

## Metode

Arbeidsflyten består av følgende trinn:

1. Pakke ut og kontrollere WAV-filene.
2. Rekonstruere metadata fra filnavnene.
3. Gruppere lydene i klassene `Normal` og `Unormal`.
4. Visualisere lyd med mel-spektrogram.
5. Beregne 13 MFCC-egenskaper per lydopptak.
6. Trene en Random Forest-modell med 200 beslutningstrær.
7. Evaluere modellen med 5-delt stratifisert kryssvalidering.

## Resultater

| Måling | Resultat |
|---|---:|
| Vanlig nøyaktighet | 90,0 % |
| Balansert nøyaktighet | 76,7 % |
| Unormale lyder riktig funnet | 38 av 38 |
| Normale lyder riktig funnet | 7 av 12 |

![Forvekslingsmatrise](results/forvekslingsmatrise.svg)

Modellen klassifiserte alle de 38 unormale lydene riktig, men feilklassifiserte 5 av 12 normale lyder som unormale. Resultatet viser derfor høy følsomhet for unormale lyder, men svakere evne til å gjenkjenne normale lyder.

Den balanserte nøyaktigheten er mer informativ enn vanlig nøyaktighet fordi datasettet inneholder langt flere unormale enn normale opptak.

## Begrensninger

- Datasettet inneholder bare 50 lungelyder.
- Lydene kommer fra en simulator og ikke fra pasienter.
- Klassene er ubalanserte.
- Flere forskjellige unormale lydtyper er slått sammen til én klasse.
- Det finnes ingen uavhengig ekstern testgruppe.
- Resultatet kan ikke overføres direkte til klinisk bruk.

## Kjør prosjektet i Google Colab

1. Last ned `HLS-CMDS.zip` fra UCI.
2. Åpne `Lungelyd_AI_analyse.ipynb` i Google Colab.
3. Velg **Kjøretid → Kjør alle**.
4. Last opp ZIP-filen når notatboken ber om det.

Notatboken finner automatisk lungelydfilene i ZIP-arkivet og ignorerer skjulte Mac-systemfiler.

## Teknologi

- Python
- Pandas og NumPy
- Librosa
- Matplotlib
- Scikit-learn

## Konklusjon

Prosjektet demonstrerer en komplett arbeidsflyt fra lydfil til evaluert maskinlæringsmodell. Resultatet er lovende som et proof of concept, men datasettet er for lite og kunstig til å dokumentere klinisk nytte. Et naturlig neste steg er å bruke et større datasett med ekte pasientopptak og skille trenings- og testdata på personnivå.

