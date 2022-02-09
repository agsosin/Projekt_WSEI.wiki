# Podsumowanie najważniejszych informacji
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

# Podsumowanie raportu
Pliki przekształcane są za pomocą SSIS i przekazywane za jego pomocą do bazy danych SQL. Na podstawie tak przetworzonych danych, raport przedstawia wizualizację wybranych zależności pomiędzy zastosowanymi środkami i wskaźnikami a przewidywanym / obecnym wskazaniem zachorowalności na COVID. 