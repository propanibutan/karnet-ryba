# 🏊 Karnet na basen — dla Ryby

Interaktywna, świąteczna aplikacja webowa w jednym pliku HTML (`index.html`), stworzona jako cyfrowy karnet na basen **Uniwersyteckiego Centrum Sportowego UMK w Toruniu** z budżetem startowym **400,00 zł**.

Projekt nie wymaga backendu ani bazy danych — wszystkie dane (wizyty, notatki, czasy dodania oraz ustawienia efektów) zapisują się automatycznie w pamięci przeglądarki (`localStorage`).

---

## ✨ Najważniejsze funkcje

* **Śledzenie budżetu (400,00 zł):**
  * dynamiczne przeliczanie pozostałego salda i wykorzystanej kwoty,
  * złoty pasek postępu budżetu,
  * szybki podgląd pozostałej liczby wejść dla dwóch taryf:
    * **19,00 zł** (60 min, pn–pt 6:45–16:00 — maks. 21 wejść),
    * **22,00 zł** (60 min, popołudnia / weekendy / święta — maks. 18 wejść).
* **Karta stempli (21 pól):**
  * siatka 3×7 okrągłych pól, w których każde zaliczone wejście zamienia się w animowaną złotą gwiazdkę `★`.
* **Notatki i historia wejść:**
  * opcjonalna notatka przy dodawaniu każdej wizyty,
  * pełna historia z datą, godziną, taryfą i możliwością usunięcia pojedynczego wpisu.
* **Świąteczno-Basenowe Podsumowanie Ryby:**
  * podgląd statystyk w dowolnym momencie (przycisk **Podsumowanie**) oraz automatyczne otwarcie po wykorzystaniu całego karnetu,
  * liczba wizyt, wydana kwota, reszta, data pierwszej i ostatniej wizyty, czas trwania sezonu, średni odstęp między treningami, najczęstszy dzień tygodnia, podział taryf oraz lista wszystkich notatek z dokładnym czasem dodania,
  * przycisk **Kopiuj podsumowanie** (gotowy tekst do wklejenia np. w wiadomości).
* **Świąteczny klimat i interaktywne dodatki:**
  * ciemna, butelkowa zieleń ze złotymi akcentami i nowoczesną czcionką bezszeryfową `Inter`,
  * padający śnieg w tle (z przełącznikiem **Śnieg: WŁ./WYŁ.**),
  * pływająca **świąteczna rybka w czapce Mikołaja** (SVG), która co kilka sekund przepływa przez ekran i w dymku rzuca humorystyczne komentarze o karnecie, pływaniu oraz nawiązania do popularnego lore science fiction (*Diuna*, *Star Wars*, *Autostopem przez Galaktykę*, *Star Trek*, *Matrix*, *Interstellar*, *Obcy*, *Cyberpunk*) — z przełącznikiem **Rybka: WŁ./WYŁ.**.

---

## 🛠️ Technologie

* **HTML5 / CSS3** (własne animacje keyframes, glassmorphism, responsywny układ),
* **Tailwind CSS** (CDN),
* **Google Fonts** (`Inter`),
* **Vanilla JavaScript** (ES6+, `localStorage`, `requestAnimationFrame`).

---

## 🚀 Jak uruchomić lokalnie

1. Pobierz plik `index.html` (lub sklonuj repozytorium).
2. Otwórz plik `index.html` bezpośrednio w dowolnej nowoczesnej przeglądarce (Chrome, Safari, Firefox, Edge).

Nie jest wymagana żadna instalacja ani budowanie projektu.

---

## 🌐 Darmowy hosting (publikacja)

Ponieważ jest to statyczna strona w jednym pliku `index.html`, możesz ją opublikować za darmo w kilka minut:

* **GitHub Pages:**
  1. Wrzuć plik `index.html` do repozytorium na GitHubie.
  2. Wejdź w **Settings → Pages**.
  3. W sekcji *Branch* wybierz `main` i folder `/ (root)`, a następnie kliknij **Save**.
* **Netlify Drop:**
  1. Wejdź na `app.netlify.com/drop`.
  2. Przeciągnij folder z plikiem `index.html`.
  3. Otrzymasz gotowy link HTTPS.

---

## 📱 Wskazówka dla użytkownika końcowego

Wszystkie zapisane wejścia i notatki są przechowywane lokalnie w `localStorage` danej przeglądarki. Aby nie stracić historii:
* korzystaj stale z jednej przeglądarki na telefonie lub komputerze,
* możesz dodać stronę **„Do ekranu głównego”**, aby używać jej jak zwykłej aplikacji mobilnej,
* nie czyść danych witryny w ustawieniach przeglądarki.

---

## 📂 Struktura repozytorium

```text
.
├── index.html   # Kompletna aplikacja (HTML, style, SVG i logika JS)
└── README.md    # Dokumentacja projektu
```