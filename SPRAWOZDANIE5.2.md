# Sprawozdanie z Zadania Laboratoryjnego nr 5 (Laboratorium 5.1 i 5.2)
**Przedmiot:** Programowanie w języku Python (`IwIK-S1`)  
**Projekt:** CineStream  
**Zespół (Autorzy):**  
1. Kamil Kapustka (nr albumu: 164836) – login Git: `Kamil7226`
2. Oliwier Skubida (nr albumu: 159197) – login Git: `OliwierSkubida`  
**Data oddania:** [do uzupełnienia]

---

## 1. Cel i Zakres Inżynierski Zadania

W laboratorium 5.1 dodaliśmy do CineStream wątek, który losuje film lub serial z katalogu i symuluje pojawienie się nowej oceny. Użytkownik może w tym czasie korzystać z menu. W wersji 5.1 główny wątek pobierał oceny z kolejki po powrocie do menu i zapisywał je do SQLite.

W laboratorium 5.2 dodaliśmy drugie źródło ocen i przekazaliśmy zapis osobnemu wątkowi. Chcieliśmy sprawdzić, czy program zapisze wszystkie poprawne oceny także wtedy, gdy użytkownik nic nie wpisuje lub kończy pracę w trakcie zapisu.

---

## 2. Architektura Rozwiązania i Struktura Modułów

* `worker.py` – klasa `CatalogSyncWorker` losuje film lub serial i ocenę od 1 do 10. W trybie 5.1 używa własnej kolejki. W 5.2 wywołuje przekazaną funkcję `submit`.
* `pipeline.py` – `RatingPipeline` uruchamia wątki, obsługuje kolejki, liczniki i zamykanie. `RatingUpdater` sprawdza każdą ocenę i zapisuje paczki do bazy.
* `main.py` – uruchamia potok przed wejściem do menu, odświeża katalog, wyświetla powiadomienia i w bloku `finally` zatrzymuje potok.
* `database.py` i `storage.py` – obsługują połączenia, historię ocen i zapis katalogu. `models.py` rozdziela ocenę użytkownika i średnią VOD.
* `test_worker.py` i `test_pipeline.py` – sprawdzają oba etapy zadania.

### Schemat potoku

| Etap | Wejście i działanie | Wynik |
| --- | --- | --- |
| 1. Dwaj producenci | VOD A i VOD B losują niezależnie jeden tytuł (film lub serial) na starcie i następnie co 5 s | Nazwa platformy, ID, tytuł, rok, ocena |
| 2. Wspólna kolejka | Obaj producenci przekazują dane do Queue(maxsize=20) | Dane czekają w kolejności dodania |
| 3. Jeden konsument | RatingUpdater pobiera do 10 elementów i sprawdza każdy z osobna | Poprawne wpisy trafiają do transakcji, błędy do kolejki komunikatów |
| 4. SQLite | Zapis historii w rating_updates i obliczenie AVG oraz COUNT dla tytułu | Średnia trafia do media_items.vod_rating i details_json |
| 5. Menu | Główny wątek pobiera komunikaty i odświeża obiekty w pamięci | Użytkownik widzi wyniki bez przerywania wpisywania danych |

Platformy są symulowane. Historia przechowuje pojedyncze oceny obu źródeł razem. Nazwę platformy pokazujemy w powiadomieniu. Do obliczania średniej wykorzystujemy całą zachowaną historię danego tytułu na danej liście. Ocena użytkownika pozostaje oddzielna.

---

## 3. Kluczowy Fragment Kodu i Uzasadnienie Inżynierskie

### Praca w tle i zatrzymanie w 5.1

```python
if self._stop_event.wait(timeout=self._interval):
    break
```

Po wysłaniu oceny wątek czeka na sygnał zakończenia lub upływ interwału. Wywołanie `set()` budzi go od razu. Blokada `Lock` chroni licznik i kopię listy filmów i seriali. Wysyłanie do kolejki odbywa się po zwolnieniu blokady.

### Pełna kolejka w 5.2

```python
while True:
    try:
        self.tasks.put(item, timeout=0.1)
        break
    except queue.Full:
        continue
```

Jeśli kolejka jest pełna, producent ponawia próbę z tą samą oceną. Dzięki temu wolniejszy zapis ogranicza tempo producentów. Licznik produkcji rośnie dopiero po dodaniu elementu.

### Zapis paczki i obsługa błędów

```python
conn.executemany("""INSERT INTO rating_updates
    (watchlist_id,title_id,title,year,rating,created_at)
    VALUES (?,?,?,?,?,?)""", rows)
```

Konsument otwiera własne połączenie SQLite z limitem oczekiwania 5 s. Po pobraniu pierwszego elementu zbiera następne do osiągnięcia limitu paczki, odebrania sygnału końca lub 0,1 s ciszy. W bloku `with conn:` rozpoczyna transakcję, sprawdza dane, zapisuje historię i aktualizuje średnie. Licznik zapisów rośnie po zatwierdzeniu transakcji.

Przy ocenie spoza skali lub nieznanym tytule program zwiększa licznik błędów pod blokadą i wysyła alert. Kolejne elementy nadal są przetwarzane. W razie błędu całej transakcji SQLite wycofuje zmiany, a niezapisane wpisy są zgłaszane jako błędy. Program nie ponawia automatycznie uszkodzonej transakcji.

Przed zapisem całego katalogu pobieramy aktualne średnie. Blokada `RLock` pozwala metodzie `save_catalog` wywołać `refresh` pod tą samą blokadą i chroni przed nadpisaniem nowej średniej starszą wartością z menu.

### Kolejność zamykania

1. Po wyborze opcji 12 główny wątek kończy pętlę menu. W bloku `finally` zatrzymuje obu producentów przez `Event` i czeka na nich przez `join()`.
2. Do kolejki trafia jeden obiekt `_STOP`, ponieważ działa jeden konsument. Za nim nie pojawią się już nowe oceny.
3. Konsument zapisuje ostatnią, nawet niepełną paczkę. W bloku `finally` wywołuje `task_done()` dla każdego pobranego elementu, również błędnego i dla wartownika.
4. `tasks.join()` czeka na rozliczenie kolejki. `consumer.join()` czeka na zamknięcie połączenia i zakończenie wątku. Menu wypisuje końcowy bilans.

---

## 4. Scenariusze Weryfikacji i Wyniki Testów

Testy uruchomiono w Pythonie 3.12.16. Testy potoku korzystają z osobnych tymczasowych baz SQLite.

### Scenariusz A – wątek z laboratorium 5.1

Polecenie `python test_worker.py`. Przeszło 7 z 7 testów. Sprawdzono start, alerty, równoczesny odczyt licznika, przerwanie oczekiwania w czasie poniżej 0,5 s przy interwale 5 s, pusty katalog, surowe dane w kolejce i zapis ocen w SQLite.

### Scenariusze B–D – potok z laboratorium 5.2

Polecenie `python test_pipeline.py`. Przeszły 4 z 4 testów.

| Test | Przebieg | Wyprodukowano | Zapisano w bazie | Błędy |
| --- | --- | ---: | ---: | ---: |
| B. test_producers | Dwa aktywne źródła, po jednej ocenie i zatrzymanie | 2 | 2 | 0 |
| C. test_errors | Oceny 8, 11, ocena dla ID 99 i na końcu 6 | 4 | 2 | 2 |
| D. test_full | Kolejka o pojemności 1, wymuszone Full i 100 zgłoszeń | 100 | 100 | 0 |
| D2. test_series | Dwie platformy oceniają serial na 6 i 8 | 2 | 2 | 0 |

W scenariuszach C i D dane podano bezpośrednio przez `submit`, aby wynik był powtarzalny. W C pojawiły się dwa alerty. Konsument nadal działał. Średnia VOD wyniosła (8 + 6) / 2 = 7, a własna ocena użytkownika pozostała równa 9. We wszystkich czterech próbach sprawdzono liczbę rekordów w SQLite, brak zaległych zadań i zakończenie trzech wątków.

W D2 po zapisaniu katalogu i ponownym otwarciu bazy serial miał średnią VOD 7,00. Ocena osobista pozostała pusta. Każda ocena dotyczy całego serialu.

### Scenariusz E – uruchomienie z menu

Na kopii projektu uruchomiono `python main.py`, wybrano 1 i następnie 12. Końcowy bilans wyniósł 2 wyprodukowane, 2 zapisane i 0 błędów. Przy dłuższej pracy liczby zależą od czasu działania programu. Dodatkowo przeszły skrypty `python test_database.py` oraz `python test_manager.py`.

**Wniosek.** W próbach z poprawnymi danymi liczba zapisanych rekordów była równa liczbie wysłanych ocen. Przy błędnych danych bilans po zamknięciu wynosił 4 = 2 zapisane + 2 odrzucone. W trakcie pracy różnica może wynikać z oczekiwania w kolejce lub trwającej transakcji.

---

## 5. Podział Pracy w Zespole

| Autor | Zakres prac w zadaniu 5 | Liczba commitów |
| --- | --- | --- |
| Kamil Kapustka | [uzupełnić według historii Git] | [uzupełnić] |
| Oliwier Skubida | [uzupełnić według historii Git] | [uzupełnić] |
