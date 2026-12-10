## Notatki z artykułów
- "IAF as a trait-like marker and P300 as a task-based measure of attention and processing speed"
- "IAF reflects a person's baseline alpha rhythm that can shape how P300 is generated and how stable attention stays over the task"
IAF reflects a person's baseline alpha rhythm that can shape how P300 is generated and how stable attention stays over the task




---
# Łączenie analizy IAF i P3 w zadaniu go/no-go

Praktyczny schemat dla danych EEG z zadania go/no-go, gdzie IAF oznacza indywidualną częstotliwość alfa.

## 1. Skąd wziąć IAF

- **Najlepiej:** z osobnego nagrania spoczynkowego (oczy zamknięte), jeśli dataset je zawiera.
- **Jeśli jest tylko zadanie:** policz IAF z okresu przed bodźcem (np. -800 do 0 ms) albo z fixation baseline, najlepiej uśredniając po próbach. Zaznacz w metodach, że to IAF z zadania, a nie ze spoczynku, bo aktywność zadaniowa tłumi alfa i przesuwa pik.
- **Metoda:** PSD (Welch), elektrody tylno-ciemieniowe i potyliczne (Pz, POz, O1, O2), okno 7-13 Hz.
  - **PAF (peak alpha frequency):** pik widma, najlepiej po odjęciu składowej aperiodycznej (specparam/FOOOF).
  - **CoG (center of gravity):** środek ciężkości widma, bardziej stabilny, gdy brak wyraźnego piku.
- Osoby bez wyraźnego piku wyklucz albo oznacz.

## 2. Wyodrębnienie P3

- **Go-P3:** ciemieniowo (Pz), ok. 300-600 ms.
- **NoGo-P3:** czołowo-centralnie (Cz/FCz), często przesunięty w stronę późniejszego okna. Często analizuje się falę różnicową NoGo minus Go.
- **Miary:** średnia amplituda w oknie (bardziej odporna niż amplituda szczytowa), latencja szczytu lub fractional area latency. Okno najlepiej wyznacz na podstawie średniej ze wszystkich osób (collapsed localizer), a nie osobno dla każdej grupy.

## 3. Jak połączyć IAF i P3

1. **Korelacja między osobami (najprostsze):** IAF vs amplituda lub latencja P3 (Spearman albo korelacja odporna). Kontroluj wiek, bo wpływa na oba, oraz RT i liczbę prób. Pamiętaj o korekcji na wielokrotne porównania.
2. **Indywidualizacja pasm:** zamiast stałego 8-12 Hz zdefiniuj pasma względem IAF (np. IAF-2 do IAF+2). Potem licz moc alfa przed bodźcem i testuj, czy przewiduje P3.
3. **Analiza pojedynczych prób (najmocniejsza):** model mieszany, np. `P3_amp ~ prestim_alpha * warunek + (1 + warunek | uczestnik)`, a IAF jako predyktor poziomu uczestnika: `... * IAF`. Można dodać też fazę alfa przy IAF tuż przed bodźcem.
4. **Czas-częstotliwość:** P3 zawiera mocną składową delta/theta, więc warto zrobić ERSP lub dekompozycję, żeby nie mylić ERP z oscylacjami wywołanymi.
5. **Mediacja:** IAF → latencja P3 → RT lub błędy komisji (false alarms w no-go). Uzasadnione, jeśli masz hipotezę o szybkości przetwarzania.

## 4. Pułapki

- IAF z zadania a IAF ze spoczynku to nie to samo.
- Za mało prób no-go (zwykle 10-20% prób) daje niestabilne P3. Sprawdź liczbę prób po odrzuceniu artefaktów.
- Różne referencje i filtry (high-pass > 0,5 Hz zniekształca P3).
- Aperiodyczne nachylenie widma (1/f) potrafi udawać różnice w alfa.

## 5. Narzędzia

- **MNE-Python** (`psd_array_welch`, `mne.stats`), **specparam**, lub EEGLAB/FieldTrip.
- Modele mieszane: `lme4` w R lub `statsmodels` w Pythonie.
