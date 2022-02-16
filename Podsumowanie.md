# Najważniejsze informacje
Pliki zewnętrzne (pliki płaskie) są przekształcane za pomocą kodu i składowane w repozytorium lokalnym (sprawdź Manual -> Wymagania).
Na pliki składają się:
   * [dane dotyczące wirusa SARS-COV-2](https://ourworldindata.org/coronavirus)
   * [dane dotyczące wirusa grypy](https://www.kaggle.com/lachmann12/weekly-influenza-reports-by-country?select=influenza_weekly.csv)
   * [wskaźniki rozwoju społecznego](http://hdr.undp.org/en/indicators/185106)
   * [Wybrane wskaźniki dotyczące danego kraju](https://data.worldbank.org/indicator/)
     * Śmiertelność (na tysiąc osób)
     * Śmiertelność (z podziałem na czynniki)
     * Procent ludności zamieszkującej miasta
     * Zagęszczenie ludności
     * Populacja danego kraju
     * Międzynarodowy przepływ ludności (turystyka)
   * Tabela krajów według pełnej nazwy, nazwy ISO (trzyliterowe), kontynentu i regionu

Wykorzystanie tych danych ma na celu uchwycenie prawidłowości i korelacji pomiędzy zaawansowaniem społeczno-gospodarczym, zagęszczeniem ludności i ruchami turystycznymi, a rozprzestrzenianiem się wirusa COVID-19. Poddany analizie będzie również wpływ wyszczepialności w danym kraju na zmniejszenie zachorowań związanych z COVID-19.
W raporcie znajdują się dodatkowe dane związane z zachorowaniem na grypę, by porównać przebieg zachorowań na inny powszechnie występujący wirus, jednak dane te są niepełne i wyciągnięcie wniosków może nie być możliwe.

# Podsumowanie raportu
Pliki przekształcane są za pomocą SSIS i przekazywane za jego pomocą do bazy danych SQL. Z 10 plików wsadowych, 6 pobieranych jest za pomocą paczek, 1 jest utworzony ze skryptu, a 3 użytkownik musi pobrać ręcznie zgodnie z instrukcją. Na podstawie tak przetworzonych danych, raport przedstawia wizualizację wybranych zależności pomiędzy zastosowanymi środkami i wskaźnikami a przewidywanym / obecnym wskazaniem zachorowalności na COVID. 