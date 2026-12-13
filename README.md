# Hotel Booking Demand: predicció de cancel·lacions de reserves hoteleres

Projecte de l'assignatura Aprenentatge Computacional

Enginyeria Informàtica, UAB, curs 2026-27.

**Autors:**
- Jordi Tulleuda Garcia (NIU 1750073)
- Pau Mundó Roca (NIU 1750419)

---

## Objectiu

Podem predir si una reserva serà cancel·lada utilitzant únicament la informació disponible en el moment de fer-la?

És un problema de classificació binària amb `is_canceled` com a variable objectiu (0: no cancel·lada, 1: cancel·lada).

---

## Conjunt de dades

Utilitzem el dataset [Hotel Booking Demand (Kaggle)](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand), amb 119.390 reserves de dos hotels de Portugal i 32 atributs, inclosa la variable objectiu.

Referència: António, N., de Almeida, A., & Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

---

## Metodologia

- Anàlisi exploratòria, valors perduts, correlacions, duplicats i possibles fonts de data leakage.
- Partició temporal de les dades i validació creuada amb quatre folds temporals.
- Preprocessament dins de pipelines i comparació de l'entrenament amb i sense duplicats.
- Baseline amb `DummyClassifier` i comparació de regressió logística, arbre de decisió, Random Forest i SVM lineal, amb cerca d'hiperparàmetres.
- Selecció segons la ROC-AUC mitjana de validació i avaluació final sobre test amb el llindar original.
- Anàlisi dels errors, dels dos hotels i de la importància dels atributs, i experiment exploratori d'ajustament del llindar sobre validació.

---

## Resultats principals

El model seleccionat és un Random Forest de 100 arbres, amb profunditat màxima de 15 i entrenament sense duplicats. La ROC-AUC mitjana de validació és de 0,7766.

| Mètrica | Test (llindar 0,50) |
|:--|--:|
| ROC-AUC | 0,8153 |
| Average precision | 0,6245 |
| Precision | 0,7626 |
| Recall | 0,0252 |
| F1-score | 0,0488 |
| Accuracy | 0,6892 |

El model mostra capacitat discriminativa, però un recall molt baix amb el llindar per defecte. En un experiment posterior sobre els folds de validació, el llindar de 0,15 augmenta el recall mitjà del 3,33% al 83,16% i l'F1-score de 0,0591 a 0,5741, a canvi d'una reducció de la precision del 61,52% al 44,39%.

Aquest ajustament s'ha plantejat després de l'avaluació inicial sobre test i no s'ha avaluat de nou sobre aquest conjunt. Caldria validar el nou llindar amb dades independents. També cal tenir en compte que no es pot garantir la disponibilitat de tots els atributs en el moment inicial de la reserva.

---

## Execució

El notebook s'ha desenvolupat amb Python 3.12.7 i `RANDOM_STATE = 42`.

1. Clonar el repositori i situar-se a l'arrel.

2. Comprovar que `hotel_bookings.csv` és a la mateixa carpeta que `hotel_bookings.ipynb`. Si no hi és, descarregar-lo de l'enllaç de Kaggle anterior.

3. Crear un entorn virtual i instal·lar les dependències:

   ```bash
   python -m pip install -r requeriments.txt
   ```

4. Obrir el notebook:

   ```bash
   python -m notebook hotel_bookings.ipynb
   ```

5. Executar les cel·les en ordre, des d'un kernel nou. Les cerques d'hiperparàmetres poden requerir temps i memòria.

---

## Declaració d'ús d'IA

| Quina eina heu fet servir | ChatGPT |
|:--|:--|
| Per a què exactament | Ajuda per debugging, optimització del codi, millora de la redacció dels textos markdown, ajuda a l'hora de trobar errors i corregir faltes d'ortografia. |
| Com heu verificat el que us ha donat | A partir de l'execució del codi, revisant els resultats i comprovant les tècniques amb el llibre i el notebook de teoria de l'assignatura. |
| Què heu decidit vosaltres | Vam decidir el problema que voliem fer, vam analitzar les dades i un cop teniem una visió general del projecte vam demanar a la IA que ens proporciones un pla de treball, el qual vam revisar, validar i implementar. També hem revisat les interpretacions i les propostes dels redactats millorats abans d'incorporar-les, comprovant que els textos continuessin sent correctes. |
| Què no heu delegat | L'escriptura i implementació del codi, la revisió dels resultats i la decisió de quines correccions aplicar. Quan hem obtingut resultats erronis o problemes, hem enviat el codi a la IA perquè ens ajudés amb el procés de depuració, però hem revisat les solucions proposades i hem acabat corregint els errors. |
