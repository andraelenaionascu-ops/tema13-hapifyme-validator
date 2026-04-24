# Hapifyme Validator

## Descriere Proiect
Acest proiect reprezintă crearea unui proiect **Maven** de la zero și implementarea testelor parametrizate folosind **TestNG**.

Obiectivul principal este validarea postărilor pentru aplicația *hapifyme*, simulând logica de business pentru acceptarea sau respingerea textului unei postări.

## Tehnologii Folosite
* **Java 11**
* **Maven** (Sistem de build)
* **TestNG** (Framework de testare)
* **Surefire Plugin** (Pentru execuția testelor)

## Structura Proiectului
* `src/main/java/com/qaschool/validators/PostValidator.java`: Conține logica de validare (SUT).
* `src/test/java/com/qaschool/validators/PostValidatorTest.java`: Conține testele unitare și DataProvider-ul.

## Logica de Validare
Metoda `getPostStatus(String postBody)` returnează:
* `ERROR_EMPTY`: Dacă textul este null sau gol.
* `ERROR_TOO_LONG`: Dacă textul depășește 250 de caractere.
* `ERROR_FORBIDDEN`: Dacă textul conține cuvântul "politică".
* `POST_VALID`: Pentru toate celelalte cazuri valide.