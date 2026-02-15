# MapPy

**Interaktywny system analizy danych Eurostat o pojazdach elektrycznych w Europie**

### Prostota użytkowania
- **Zero konfiguracji** - po prostu uruchom i załaduj dane Excel
- **Intuicyjny interfejs webowy** - wszystko działa w przeglądarce
- **Drag & drop** - przeciągnij pliki Eurostat i analizuj

### Wartość biznesowa
- **Wizualizacja trendów rynkowych** - błyskawiczny wgląd w rozwój elektromobilności w Europie
- **Analiza porównawcza** - zestawienie krajów i regionów na interaktywnych mapach
- **Raportowanie PDF** - profesjonalne raporty
- **Filtrowanie czasowe** - dowolne zakresy lat (2013-2022)

### Główne funkcje
- **Wykresy słupkowe** z porównaniem wielu krajów
- **Mapy interaktywne** Europy i Polski z wizualizacją danych
- **Export do PDF** - gotowe raporty analityczne
- **Przetwarzanie w czasie rzeczywistym** - natychmiastowa aktualizacja wykresów

## Szybki start

```bash
pip install streamlit pandas plotly folium streamlit-folium reportlab openpyxl

streamlit run app.py
```

## Jak używać?

1. **Załaduj dane** - Przeciągnij pliki Excel z Eurostat:
   - `env_waselvt.xlsx` (dane środowiskowe)
   - `tran_r_elvehst.xlsx` (dane transportowe)

2. **Wybierz zakres lat** - Ustaw slider w panelu bocznym

3. **Eksploruj**:
   - Przeglądaj mapy interaktywne
   - Porównuj kraje na wykresach
   - Generuj raporty PDF

## Technologia

**Nowoczesny stack Python:**
- **Streamlit** - interfejs webowy
- **Plotly** - interaktywne wykresy
- **Folium** - mapy geograficzne
- **Pandas** - przetwarzanie danych
- **ReportLab** - generowanie PDF

**Architektura:**
- Wzorce projektowe (Strategy, Observer)
- Czysta separacja warstw (data/visual/utils)
- Łatwa rozbudowa i testowanie

## Struktura projektu

```
MapPy/
├── app.py                 # Główna aplikacja Streamlit
├── src/
│   ├── data/              # Ładowanie i przetwarzanie danych
│   ├── visual/            # Wizualizacje (mapy, wykresy, PDF)
│   └── utils/             # Konfiguracja i wzorce
└── in/                    # Katalog na dane wejściowe
```
