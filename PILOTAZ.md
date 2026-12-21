# Absolwenci 2030

Prototyp ankiety pracodawców dla projektu Executive MBA. Treść opiera się na wersji 0.3 ankiety. Wersja interaktywna 0.4 do pilotażu wprowadza dobór tematów według funkcji biznesowej.

[Otwórz ankietę](https://absolwenci-2030.vercel.app/)

## Scenariusze do testów
1. Wybierz finanse. Otwórz zakres i odznacz kontrolę jakości. Liczba ocen spadnie z 18 do 16.
2. Przejdź do końca, odśwież stronę, wpisz uwagę i pobierz CSV lub JSON. Wyślij uwagi prowadzącemu swoim zwykłym kanałem.
3. Zacznij nowy test. Porównaj produkcję z HR. Sprawdź też własny obszar oraz pełny zestaw 28 ocen.

## Dane i analiza
Odpowiedzi są przechowywane lokalnie w przeglądarce. Nie ma centralnej bazy ani mechanizmu wysyłania odpowiedzi. Używaj fikcyjnych danych i rozpocznij nowy test przed oddaniem wspólnego urządzenia innej osobie. Czas testu obejmuje przerwy.

Plik CSV ma kodowanie UTF-8 z BOM i separator średnikowy. test_id łączy wiersze z jednej próby. Każdy eksport zawiera tylko wybrane tematy. Nieobecny kod oznacza pominięcie pytania. ND oznacza „nie dotyczy”, TP „trudno powiedzieć”, a 0 „bez zmian”. Liczby od −2 do +2 opisują kierunek i siłę oczekiwanej zmiany znaczenia. JSON zawiera również nazwy wybranych obszarów.

Część wspólna obejmuje K01–K04 oraz po dwie pozycje S01, S03, S04 i S12. Pozostałe osiem tematów można włączyć lub wyłączyć. Profil sugeruje trzy z nich. Branża i funkcja są osobne. Zespół dobiera uczestników spoza sektora medycznego. Brak automatycznej weryfikacji branży. 

Dane startowe w index.html to areas (profile i przykłady), domains (pary umiejętności), K (rodzaje wiedzy) oraz core i extra (zakres). Po zmianie schematu zmień również identyfikator lokalnego zapisu key.
