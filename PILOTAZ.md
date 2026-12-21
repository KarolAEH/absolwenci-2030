# Absolwenci 2030

[Otwórz ankietę dla pracodawców](https://absolwenci-2030.vercel.app/)

Wersja 0.5 pilotażu Executive MBA zawiera wyłącznie pytania zamknięte. Respondent wybiera jeden główny obszar odpowiedzialności z 12 możliwości. Osobno zaznacza branżę organizacji i stanowisko absolwenta. Pozycje „Inny obszar” i „Inna branża” nie wymagają opisu. Do pilotażu zapraszamy osoby spoza sektora medycznego.

## Scenariusze do testów

1. Wybierz finanse oraz produkcję przemysłową. Sprawdź listę stanowisk. Wskaż po jednym lub dwóch priorytetach w zakresie wiedzy i umiejętności.
2. Wybierz konkretne grupy kierunków w 2026 r. i inne w 2030 r. Zmień prognozę na „Takie jak w 2026 r.” i upewnij się, że dodatkowa lista znika.
3. Oceń 18 pozycji. Wskaż do trzech priorytetów na 2030 r. oraz przewidywane zmiany. Sprawdź, czy tylko odpowiedź „Tak” otwiera listę przyczyn.
4. Po zakończeniu możesz ocenić dopasowanie pytań i pobrać wyniki. Odśwież stronę, sprawdź podsumowanie i porównaj je z eksportem. Rozpocznij nowy test w innym obszarze.

## Jak odczytać wyniki

Wszyscy oceniają K01–K04 oraz po dwie pozycje S01, S03, S04 i S12. Pozostałe sześć ocen wynika z wyboru obszaru odpowiedzialności. Między obszarami porównuj tylko wspólne pozycje. Brak pytania w danym profilu nie jest oceną zerową. ND oznacza „nie dotyczy”, TP „trudno powiedzieć”, a 0 „bez zmian”. Liczby od −2 do +2 opisują kierunek i siłę oczekiwanej zmiany znaczenia.

CSV używa UTF-8 z BOM i separatora średnikowego. Pole test_id łączy wiersze z jednej próby. Każdy wybór w pytaniu wielokrotnym ma oddzielny wiersz z tym samym kodem pytania. W JSON odpowiedzi wielokrotne są tablicami. Kolejność odpowiedzi nie oznacza rankingu. Pytania warunkowe pojawiają się w eksporcie tylko wtedy, gdy dotyczyły respondenta.

## Dane testowe

Odpowiedzi pozostają lokalnie w przeglądarce pod wybranym adresem. Brak centralnej bazy i automatycznej wysyłki. Zapis wersji 0.4 nie jest importowany do wersji 0.5. Czas testu obejmuje przerwy. Uruchom nowy test przed przekazaniem wspólnego urządzenia innej osobie.
