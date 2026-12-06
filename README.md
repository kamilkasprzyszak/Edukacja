# Pakiet Narzędzi Rachunkowości i Onboardingowych (SKwP / UoR / Handel)

Repozytorium zawiera praktyczne, lekkie aplikacje webowe (`HTML5`, `CSS3`, `Vanilla JavaScript ES6`) zaprojektowane do **przyspieszania dekretacji księgowej**, nawigacji po przepisach **Ustawy o Rachunkowości (UoR)** oraz **skracania czasu wdrożenia (onboardingu) nowych pracowników** w działach handlowo-logistycznych.

Wszystkie narzędzia działają natychmiast w przeglądarce (offline, zero zewnętrznych zależności) i łączą wiedzę merytoryczną z kursu **Stowarzyszenia Księgowych w Polsce (SKwP)** z interaktywnym wyszukiwaniem i metodą *Active Recall*.

---

## Zawartość repozytorium (1:1 z kodem źródłowym)

### 1. [`Księgowość/Wyszukiwarka Kont Księgowych`](./Księgowość/Wyszukiwarka%20Kont%20Księgowych)
* **Plik główny:** `Wyszukiwarka.html`
* **Problem biznesowy:** Początkujący księgowi i pracownicy działów finansowych tracą czas na wertowanie zakładowego planu kont przy nietypowych opisach na fakturach kosztowych.
* **Rozwiązanie:** Wyszukiwarka czasu rzeczywistego (*Live Search*) obejmująca zespoły kont `0–8` wg standardu szkoleniowego **SKwP**. Mapuje potoczne określenia z dokumentów (np. *„paliwo”*, *„czynsz”*, *„prąd”*, *„mandat”*) bezpośrednio na właściwy numer konta oraz jego charakter księgowy (**Aktywne Wn**, **Pasywne Ma**, **Kosztowe**, **Przychodowe**, **Aktywno-Pasywne**).

<img width="900" alt="Wyszukiwarka Kont Księgowych SKwP" src="https://github.com/user-attachments/assets/d822a3a8-2d4d-456d-8a86-20e7b75093fe" />

---

### 2. [`Księgowość/UoR Bilans`](./Księgowość/UoR%20Bilans)
* **Plik główny:** `bilans.html`
* **Problem biznesowy:** Ręczne przeszukiwanie tekstu Ustawy o Rachunkowości w PDF w celu sprawdzenia układu pozycji sprawozdawczych dla różnych typów podmiotów.
* **Rozwiązanie:** Interaktywne, wielopoziomowe drzewo bilansu obsługujące **wszystkie 5 załączników do UoR** (Załącznik 1 – Jednostki Inne, Załącznik 2 – Banki, Załącznik 3 – Zakłady Ubezpieczeń, Załącznik 4 – Jednostki Mikro, Załącznik 5 – Jednostki Małe) z filtrowaniem na żywo i automatycznym rozwijaniem ścieżki nadrzędnej.

<img width="900" alt="Wyszukiwarka Pozycji Bilansowych UoR" src="https://github.com/user-attachments/assets/c6d9c07a-31ee-47a8-82c4-3c62d3563333" />

---

### 3. [`Księgowość/Trener Księgowy`](./Księgowość/Trener%20Księgowy)
* **Plik główny:** `ksiegowy.html`
* **Rozwiązanie:** Proceduralny generator zadań bilansowych i symulator klasyfikacji Aktywów oraz Pasywów dla 4 sektorów gospodarki (Produkcja, Handel i E-commerce, IT/Usługi, Rolnictwo) wraz z wbudowanym case study (`MED-POL S.A.`), walidacją błędów w czasie rzeczywistym oraz kalkulatorem brakującego kapitału podstawowego (`Aktywa = Pasywa`).

---

### 4. [`Handel/Branża Meblarska`](./Handel/Branża%20Meblarska)
* **Pliki źródłowe:** `Meblomaster.html`, `script.js`, `style.css`
* **Problem biznesowy:** Długi czas wdrażania nowych sprzedawców i logistyków, którzy muszą posługiwać się na pamięć dziesiątkami 4-cyfrowych indeksów systemowych dostawców oraz terminami realizacji zamówień.
* **Rozwiązanie:** Narzędzie onboardingowe łączące fiszki skojarzeniowe, dynamiczny moduł quizu w 3 kierunkach (*Indeks → Dostawca*, *Dostawca → Indeks*, *Dostawca → Czas dostawy*) oraz moduł treningu pamięciowego.

<img width="900" alt="MebloMaster Onboarding" src="https://github.com/user-attachments/assets/e9df9d57-7c51-4bbb-ad71-35682f1928f6" />

---

## Stack technologiczny
* **Frontend:** HTML5, CSS3 (zmienne CSS, responsywny układ wielokolumnowy, Dark Mode)
* **Logika:** Vanilla JavaScript (ES6+) — filtrowanie struktur drzewiastych JSON, walidacja reguł bilansowych, zero zewnętrznych bibliotek
* **Domena:** Rachunkowość finansowa (SKwP, Ustawa o Rachunkowości), procesy handlowo-logistyczne
