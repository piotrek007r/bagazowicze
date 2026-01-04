# Bagażowicze - Strona Internetowa Firmy Transportowej

![Bagażowicze](assets/img/symbol.png)

## 📋 Opis Projektu

Profesjonalna strona internetowa dla firmy **Bagażowicze** - specjalizującej się w przeprowadzkach, transporcie bagażowym oraz reorganizacji biur w Warszawie i okolicach. Projekt został stworzony z myślą o zaprezentowaniu szerokiej oferty usług firmy oraz umożliwieniu łatwego kontaktu z klientami.

## 🚀 Funkcjonalności

- **Responsywna nawigacja** - z menu hamburgerowym na urządzeniach mobilnych
- **Sekcja "O nas"** - prezentacja firmy i jej wartości
- **Oferta usług**:
  - Przeprowadzki prywatne
  - Taxi bagażowe
  - Reorganizacja biur
  - Montaż mebli
- **Opinie klientów** - interaktywny slider z recenzjami
- **Galeria zdjęć** - prezentacja realizacji i floty pojazdów
- **Cennik** - przejrzysta tabela cenowa z różnymi wariantami usług
- **Formularz kontaktowy** - umożliwiający szybki kontakt z firmą
- **Sekcja doświadczenia** - współpraca z różnymi firmami

## 🛠️ Technologie

Projekt został zbudowany przy użyciu:

- **HTML5** - semantyczna struktura strony
- **CSS3** - stylowanie i responsywność
- **JavaScript (Vanilla)** - interaktywność i dynamiczne funkcje
- Bez wykorzystania frameworków - czysty, wydajny kod

## 📁 Struktura Projektu

```
bagazowicze/
├── index.html              # Główna strona
├── Gallery/                # Sekcja galerii
│   ├── index.html
│   └── src/
│       ├── gallery.css
│       └── gallery.js
├── src/
│   ├── script/
│   │   └── main.js        # Główna logika JavaScript
│   └── styles/
│       └── main.css       # Główne style CSS
├── assets/
│   ├── img/               # Obrazy i zdjęcia
│   └── icons/             # Ikony
└── Resources/             # Dodatkowe zasoby
```

## 💻 Instalacja i Uruchomienie

Projekt jest statyczną stroną HTML i nie wymaga instalacji dodatkowych zależności.

### Metoda 1: Bezpośrednie otwarcie

```bash
# Sklonuj repozytorium
git clone https://github.com/piotrek007r/bagazowicze.git

# Przejdź do katalogu projektu
cd bagazowicze

# Otwórz plik index.html w przeglądarce
```

### Metoda 2: Lokalny serwer

```bash
# Użyj prostego serwera HTTP (Python)
python -m http.server 8000

# lub dla Python 2
python -m SimpleHTTPServer 8000

# Otwórz przeglądarkę i przejdź do
# http://localhost:8000
```

### Metoda 3: Live Server (VS Code)

1. Zainstaluj rozszerzenie "Live Server" w VS Code
2. Otwórz folder projektu w VS Code
3. Kliknij prawym przyciskiem na `index.html`
4. Wybierz "Open with Live Server"

## 🎨 Główne Komponenty

### Nawigacja
- Responsywne menu z płynnym przewijaniem do sekcji
- Hamburger menu dla urządzeń mobilnych
- Fixowana pozycja podczas scrollowania

### Sekcje
1. **Hero Section** - Atrakcyjny baner powitalny
2. **O nas** - Informacje o firmie
3. **Oferta** - Zakładkowy system prezentacji usług
4. **Opinie** - Slider z recenzjami klientów
5. **Doświadczenie** - Referencje od firm
6. **Cennik** - Interaktywna tabela z cenami
7. **Galeria** - Zdjęcia z realizacji
8. **Kontakt** - Formularz kontaktowy

### Interaktywność
- Smooth scrolling między sekcjami
- Slider opinii z przyciskami nawigacyjnymi
- System zakładek w sekcji oferty
- Responsywne tabele cenowe
- Formularz z walidacją

## 📱 Responsywność

Strona jest w pełni responsywna i dostosowuje się do różnych rozmiarów ekranów:
- **Desktop** - pełna funkcjonalność
- **Tablet** - zoptymalizowany layout
- **Mobile** - uproszczona nawigacja z hamburger menu

## 🎯 Główne Funkcje JavaScript

```javascript
// Smooth scrolling do sekcji
scrollToPosition(e)

// Obsługa menu mobilnego
hamburgerIcon.addEventListener()

// Slider opinii
opinionsSlider()

// System zakładek oferty
offerTabsNavigation()
```

## 📞 Informacje Kontaktowe

**Bagażowicze Piotr Ruszkiewicz**
- Adres: Al. Prymasa Tysiąclecia 42/323, 01-242 Warszawa
- Telefon: 530 119 815
- Godziny: pon-nd w godz. 8-22
- NIP: 7441480547

## 🌐 Demo

Projekt został wdrożony na platformie Netlify:
[https://bagazowicze.netlify.app](https://bagazowicze.netlify.app)

## 📝 Licencja

Projekt stworzony dla firmy Bagażowicze. Wszelkie prawa zastrzeżone.

## 👨‍💻 Autor

Projekt portfolio wykonany dla firmy transportowej działającej na terenie Warszawy i okolic.

---

## 🔧 Możliwe Rozszerzenia

- Integracja z Google Maps
- System rezerwacji online
- Panel administracyjny CMS
- Blog z poradami dotyczącymi przeprowadzek
- Kalkulator kosztów przeprowadzki
- Integracja z systemem płatności online

## 📊 Wydajność

- Szybkie ładowanie dzięki optymalizacji obrazów
- Minimalistyczny kod JavaScript
- Brak zbędnych zależności
- SEO-friendly struktura HTML

## 🐛 Znane Problemy

Projekt jest w fazie produkcyjnej i działa stabilnie. W razie wykrycia błędów prosimy o kontakt.

---

**Projekt stworzony z myślą o profesjonalnej prezentacji usług transportowych i przeprowadzkowych.**
