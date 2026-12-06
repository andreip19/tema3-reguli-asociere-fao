# Analiza algoritmilor pentru descoperirea regulilor de asociere și aplicarea lor pe seturi de date FAO privind consumul alimentar

**Tema 3 – Studiu de caz comparativ: Apriori și FP-Growth**  
**Student:** Petrea Andrei  
**Disciplina:** Învățare automată | CTI, anul IV, semestrul I

## Descriere

Proiectul analizează și compară algoritmii **Apriori** și **FP-Growth** pentru descoperirea mulțimilor frecvente și a regulilor de asociere în date individuale privind consumul alimentar. Experimentele au fost realizate în Python, în Google Colab, folosind biblioteca `mlxtend`.

Sunt analizate două studii disponibile prin FAO/WHO GIFT:

- **Mexic:** Mexican National Health and Nutrition Survey 2012 (ENSANUT), participanți adulți;
- **Peru:** Food and Nutrition Surveillance by Life Stages – VIANEV Adults 2017–2018.

Unitatea de analiză este participantul adult, iar tranzacția reprezintă alimentele raportate în prima zi de consum (`SURVEY_DAY = 1`). Rețetele disaggregate sunt grupate la nivel de rețetă, iar alimentele simple și preparatele nedisagregate sunt reprezentate prin codurile de bază FoodEx2.

## Conținutul repository-ului

- `Tema_3_FP_Growth_Apriori_Mexic_Peru.ipynb` – notebook-ul cu preprocesarea, analiza descriptivă, One-Hot Encoding, rularea algoritmilor și analiza regulilor de asociere;
- `requirements.txt` – bibliotecile Python necesare.

## Deschiderea notebook-ului

Notebook Google Colab:  
https://colab.research.google.com/drive/1Kk_rNtFqagzQKTBetRXrDfdR1IGB1wIh?usp=sharing

Repository GitHub:  
https://github.com/andreip19/tema3-reguli-asociere-fao

## Rularea proiectului

1. Deschide notebook-ul în Google Colab.
2. Obține fișierele microdate din catalogul FAO/WHO GIFT, respectând condițiile de acces și utilizare ale fiecărui studiu.
3. Încarcă arhivele obținute în sesiunea Colab, conform instrucțiunilor din notebook.
4. Execută celulele în ordine, de la început până la final.
5. Notebook-ul construiește tranzacțiile, generează matricele binare, execută Apriori și FP-Growth și exportă tabele și grafice agregate.

Instalarea locală a dependențelor, într-un mediu Python compatibil:

```bash
pip install -r requirements.txt
```

Notă: notebook-ul a fost dezvoltat și testat în Google Colab. Căile de fișiere și pașii de încărcare a microdatelor pot necesita adaptare pentru rularea locală.

## Configurația experimentului principal

| Parametru | Valoare |
|---|---:|
| Support minim | 0,02 (2%) |
| Confidence minim | 0,50 (50%) |
| Prag pentru reguli pozitive | Lift > 1 |
| Lungime maximă itemset | 3 |
| Repetări pentru măsurarea timpului | 2; se raportează mediana |

## Rezultate sintetice

| Țară | Tranzacții | Itemseturi frecvente | Reguli | Reguli cu lift > 1 |
|---|---:|---:|---:|---:|
| Mexic | 2.713 | 293 | 264 | 183 |
| Peru | 914 | 470 | 398 | 301 |

În configurația testată, Apriori și FP-Growth au produs aceleași itemseturi și reguli. Apriori a avut un timp median de 0,0554 s în Mexic și 0,0270 s în Peru, iar FP-Growth 5,3617 s, respectiv 1,0887 s. Rezultatul este specific datelor, parametrilor, implementării `mlxtend` și runtime-ului Google Colab utilizat; nu demonstrează că Apriori este în general mai rapid decât FP-Growth.

## Surse de date

- FAO/WHO GIFT – Global Individual Food Consumption Data Tool: https://www.fao.org/gift-individual-food-consumption/data/en/
- Mexic – ENSANUT 2012: https://microdata.fao.org/index.php/catalog/2938/study-description
- Peru – VIANEV Adults 2017–2018: https://microdata.fao.org/index.php/catalog/2921/study-description
- Documentația `mlxtend` – Frequent Patterns: https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/

## Notă privind datele și confidențialitatea

**Microdatele individuale FAO nu sunt incluse în acest repository.** Utilizatorii trebuie să acceseze separat datele prin paginile oficiale și să respecte condițiile de utilizare și redistribuire. Nu încărcați arhivele originale, tabele la nivel de participant, identificatori de participanți sau tranzacții individuale. Repository-ul este destinat codului sursă, documentației și eventualelor rezultate agregate care pot fi publicate conform condițiilor FAO.

## Limitări

Analiza folosește prima zi de consum pentru participanții adulți disponibili în fișierele descărcate și nu aplică ponderile de eșantionare sau planurile complexe ale sondajelor. Rezultatele descriu eșantioanele prelucrate și nu trebuie interpretate ca estimări reprezentative la nivel național. Asocierea nu implică o relație cauzală. Timpii sunt specifici runtime-ului testat și celor două execuții efectuate pentru fiecare algoritm.
