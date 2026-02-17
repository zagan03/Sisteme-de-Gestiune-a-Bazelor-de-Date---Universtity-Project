# ⚽ Proiect SGBD - Statistici FC Barcelona

Acest proiect reprezintă o bază de date relațională complexă, dezvoltată în **Oracle Database 19c**, destinată gestionării și analizei performanței sportive a clubului de fotbal FC Barcelona.


## 📝 Descriere Generală

Sistemul modelează activitatea clubului FC Barcelona, stocând informații detaliate despre meciuri, jucători, antrenori, competiții și sezoane. Acoperă atât competițiile interne (La Liga, Cupa Regelui, Supercupa), cât și cele internaționale (UEFA Champions League).

**Utilitate:**
Baza de date permite generarea de statistici complexe, precum eficiența jucătorilor, istoricul antrenorilor, evoluția în diverse competiții și analiza detaliată a evenimentelor din timpul meciurilor (goluri, sancțiuni).

## 🛠️ Tehnologii Utilizate

* **SGBD:** Oracle Database 19c
* **IDE:** Oracle SQL Developer
* **Modelare:** Draw.io (pentru diagramele ERD și Conceptuale)
* **Limbaje:** SQL, PL/SQL

## 🗂️ Structura Bazei de Date

Baza de date conține minim 6 entități independente și relații complexe (inclusiv many-to-many). Principalele entități gestionate sunt:

* **Meciuri & Competiții:** Detalii despre fiecare partidă disputată.
* **Jucători & Antrenori:** Datele staff-ului și lotului FC Barcelona.
* **Evenimente:** Goluri marcate, cartonașe/sancțiuni.
* **Logistica:** Stadioane, posturi TV care transmit meciurile.

## 🚀 Funcționalități Implementate (PL/SQL)

Proiectul demonstrează utilizarea avansată a limbajului procedural PL/SQL prin următoarele implementări:

1.  **Colecții:** Utilizarea a 3 tipuri de colecții (Varray, Nested Tables, Associative Arrays) într-un singur bloc logic.
2.  **Cursoare:** Implementarea de cursoare parametrizate și dependente (cursor în cursor).
3.  **Funcții Stocate:** Funcții complexe care interoghează minim 3 tabele și tratează excepțiile (`NO_DATA_FOUND`, `TOO_MANY_ROWS`).
4.  **Proceduri Stocate:** Proceduri cu parametri și excepții proprii (definite de utilizator).
5.  **Triggere (Declanșatori):**
    * Trigger LMD la nivel de comandă.
    * Trigger LMD la nivel de linie (row-level).
    * Trigger LDD (pentru evenimente de tip `CREATE`, `ALTER`, `DROP`).
