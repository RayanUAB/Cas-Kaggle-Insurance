# Cas Kaggle - Insurance

## Objectiu

L'objectiu d'aquest projecte és predir les despeses mèdiques (`charges`) d'una persona a partir de sis atributs: `age`, `sex`, `bmi`, `children`, `smoker` i `region`. Es tracta d'un problema de regressió.

## Dataset

Utilitzem el dataset [Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance), disponible a Kaggle. Conté inicialment 1.338 registres i 7 columnes.

## Resultats principals

En l'anàlisi exploratòria hem vist que `smoker` és l'atribut amb més relació amb les despeses mèdiques. També hem observat que la relació entre `bmi` i `charges` és molt més forta entre les persones fumadores.

El model final és un **Random Forest** (200 arbres, `min_samples_leaf=5`), triat pel MAE més baix a la validació creuada. Al test obté un **MAE de 2.393** i un **R² de 0,90**, davant d'un MAE de 8.548 de la baseline (la mediana).

## Execució

1. Clonar o descarregar el repositori.
2. Col·locar `insurance.csv` a la mateixa carpeta que `APC_Cas_Kaggle_2026_v2.ipynb`.
3. Instal·lar les dependències amb `pip install -r requirements.txt`.
4. Obrir el notebook a VS Code o Jupyter i executar les cel·les en ordre.

## Ús d'IA

Hem utilitzat eines d'IA com a suport durant el projecte:

- **ChatGPT**: per organitzar el notebook, revisar el codi i redactar les explicacions dels apartats 2.1 i 2.2.
- **Claude**: ens ha ajudat a programar i redactar l'apartat 2.3 (avaluació final del model al test, gràfiques de resultats, anàlisi d'errors per subgrups, importància dels atributs, cas d'ús i possibles millores).

**Reflexió crítica:** les eines d'IA ens han ajudat a estructurar el treball i a escriure el codi més ràpid, però no les hem fet servir per prendre les decisions del projecte sense revisar-les. Hem executat tot el notebook, hem comprovat que els números del text coincideixen amb els resultats obtinguts i que les conclusions de l'apartat 2.3 quadren amb el que havíem vist a l'EDA (per exemple, la importància de `smoker` i la relació entre `bmi` i `charges` en els fumadors). També hem vist que, si no s'entén bé cada gràfica, és fàcil acceptar una interpretació que sona bé però que no està justificada, i per això hem revisat cada conclusió abans d'incloure-la.
