# Chińskie ataki na amerykańskie modele LLM: destylacja wiedzy i komodytyzacja cen

Statyczna wersja HTML pogłębionego raportu tematycznego o tym, jak chińskie modele językowe open-weight (DeepSeek, Alibaba Qwen, Moonshot Kimi, Zhipu GLM, MiniMax, Xiaomi MiMo) zmieniają rynek modeli AI: zarzuty o destylację wiedzy z modeli amerykańskich, mechanika samej destylacji, komodytyzacja cen i dostępu oraz implikacje geopolityczne i inwestycyjne. Strona wygenerowana z vaultu Obsidian, hostowana na GitHub Pages.

## Co tu jest

- **8 sekcji tematycznych**: rama narracyjna "ataku", jak działa destylacja wiedzy LLM, mapa chińskich labów open-weight, zarzuty/dowody/wykrywanie destylacji, prawo/ToS/obrona techniczna, komodytyzacja cen i ekonomia dostępu, skuteczność i udział w użyciu, geopolityka/chipy/implikacje inwestycyjne.
- **Każda istotna liczba ma źródło i cytat-dowód** w załączniku "Dane źródłowe" danej notatki, z oznaczeniem wiarygodności (🔵 źródło pierwotne / 🟠 wtórne / 🔴 słabe).
- **7 figur**: 6 własnych wykresów Mermaid z twardych liczb (ceny API, rozkład wykrytych interakcji destylacyjnych, koszt treningu DeepSeek-V3, udział chińskich modeli na OpenRouter, SWE-bench, coding) oraz 1 figura zewnętrzna (benchmarki DeepSeek-V3, arXiv:2412.19437, Fig. 1).
- **Interaktywny graf** sieci powiązań (`graf.html`), **wyszukiwarka** pełnotekstowa (klawisz `/`) oraz **`raport-flat.html`** - cały raport na jednej stronie.

## Struktura repozytorium

```
index.html        - mapa raportu (MOC)
NN-*.html         - 8 sekcji tematycznych
raport-flat.html  - caly raport na jednej stronie
graf.html         - interaktywny graf sieci powiazan
static/           - CSS, JS, indeks wyszukiwania, dane grafu
assets/           - figury i obrazy
vault/            - zrodlowe notatki .md
_build_site.py    - generator strony z vaultu
```

## Reprodukcja

```
python _build_site.py
```

Generator czyta vault Obsidian (`00 - MOC.md`, `NN - *.md`), rozwiązuje wikilinki i embeddy, renderuje Mermaid, buduje backlinki, graf i wyszukiwarkę, po czym zapisuje statyczny serwis.
