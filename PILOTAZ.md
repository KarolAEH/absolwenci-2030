# Absolwenci 2030

[Otwórz ankietę dla pracodawców](https://absolwenci-2030.vercel.app/)

Wersja 0.6 wdraża model pomiaru ze słownika badawczego 0.1. Wszyscy pracodawcy oceniają te same elementy przygotowania absolwentów do pracy. Wybór funkcji zmienia przykłady, a zakres pytań i skale pozostają wspólne. Zapraszamy osoby spoza branży medycznej. Wszystkie odpowiedzi pochodzą z list zamkniętych.

## Co sprawdzić w pilotażu

1. Wybierz finanse w firmie produkcyjnej. Podaj wielkość organizacji i doświadczenie w rekrutacji. W drugim teście porównaj przykłady z inną funkcją.
2. Oceń poziom wymagany od osoby rozpoczynającej pracę osobno dla 2026 i 2030 r. Sprawdź, czy jasna jest różnica między brakiem wymogu, dostępem do źródła i samodzielnym działaniem.
3. Oceń obie umiejętności każdej pary. Dla S02 możesz przetestować scenariusz spadku znaczenia standardowych analiz i wzrostu znaczenia interpretacji. Na koniec opcjonalnie wskaż do pięciu umiejętności najważniejszych obecnie.
4. Wybierz do trzech dziedzin zyskujących i do trzech tracących na znaczeniu. Sprawdź, czy nie da się zaznaczyć tej samej dziedziny w obu grupach.
5. Wybierz maksymalnie trzy pozycje o największej zmianie w Twojej ocenie. Wskaż przyczyny oddzielnie dla każdej, a potem poziom wykorzystania AI. Gdy brak policzalnych zmian, część o przyczynach jest pomijana. Po korekcie oceny ponownie wybierz przyczyny dla zmienionej pozycji.
6. Zmierz czas wypełnienia bez przerw, sprawdź podsumowanie, odśwież stronę, pobierz JSON lub CSV i porównaj wyniki.

## Odczyt danych

- K01–K04 obejmują wiedzę faktograficzną, konceptualną, proceduralną i metapoznawczą. K05–K08 obejmują wiedzę specjalistyczną, kontekstową, interdyscyplinarną oraz technologiczną i dotyczącą AI. Oba wymiary mogą się pokrywać. Nie sumuj ich w jeden wynik.
- Dla każdej kategorii są dwie oceny od 0 do 4. Pole delta oznacza poziom w 2030 r. minus poziom w 2026 r. Wartość 0 w surowej ocenie oznacza wiedzę niewymaganą.
- S01–S12 obejmują po dwie oddzielne umiejętności A i B. Każda ocena ma skalę od −2 do +2. Zero oznacza brak istotnej zmiany. Pole gap oznacza B minus A. Dodatnia różnica oznacza wyższą ocenę zmiany dla B, także gdy obie oceny wskazują spadek.
- ND oznacza „nie dotyczy”, TP oznacza „trudno powiedzieć”. Jeśli jedno z porównywanych wskazań ma taki kod, różnica pozostaje pusta w CSV i ma wartość null w JSON. Surowe kody pozostają dostępne. W analizie podaj liczebności, rozkłady odpowiedzi i odsetki ND oraz TP oddzielnie. Różnice na skalach porządkowych służą orientacyjnemu opisowi.
- Wskazania przyczyn odnoszą się do wybranych pozycji K lub S. Rozdzielamy wsparcie pracy, dostęp do wiedzy i przejęcie zadania przez AI od innych technologii i zmian biznesowych. To opinie respondentów. Na ich podstawie nie można wnioskować o faktycznym wpływie przyczynowym AI.
- Dziedziny D01–D25 należą do roboczego słownika projektu. Nie przypisano im kodów ESCO. NONE oznacza brak przewidywanego wzrostu lub spadku w danej grupie. Brak wskazania w pytaniu opcjonalnym oznacza pominięcie.
- CSV używa UTF-8 z BOM i separatora średnikowego. Pole test_id łączy wiersze z jednej próby. Każde wskazanie wielokrotne zajmuje osobny wiersz. JSON zawiera tablice. Kolejność wskazań nie oznacza rankingu.

## Zakres i prywatność

To pilotaż części dla pracodawców. Porównanie ze studentami wymaga oddzielnych odpowiedzi na te same pytania. Nie łącz wyników z wersją 0.5 bez sprawdzenia zgodności pytań i skal.

Odpowiedzi pozostają lokalnie w przeglądarce pod wybranym adresem. Brak centralnej bazy i automatycznej wysyłki. Poprzednie zapisy nie są importowane. Czas testu obejmuje przerwy. Rozpocznij nowy test przed przekazaniem wspólnego urządzenia innej osobie.
