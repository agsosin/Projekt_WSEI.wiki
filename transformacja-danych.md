Pliki pobierane z Internetu są zapisywane w obrębie lokalizacji dysku wskazanej przez użytkownika w punkcie "przygotowanie lokalizacji" manuala.

# Transformacja danych COVID (_COVID.csv_)
Transformacja pliku z danymi o COVID ogranicza się do usunięcia danych podsumowujących poszczególny region (kod kraju ISO nie występuje w trzyznakowej postaci) oraz usunięcia kolumn, które dostarczają niewielką (poniżej 20% istniejących wartości) ilość danych.

Usunięte kolumny:

<a href="https://i.ibb.co/rFT5Tw2/COVID-deleted.png"><img src="https://i.ibb.co/rFT5Tw2/COVID-deleted.png" alt="COVID-deleted"></a>

Ograniczenie błędnych ISO:

<a href="https://i.ibb.co/6ynVrYx/COVID-ISO.png"><img src="https://i.ibb.co/6ynVrYx/COVID-ISO.png" alt="COVID-ISO"></a>

Data flow:

<a href="https://i.ibb.co/R79HC1G/COVID-flow.png"><img src="https://i.ibb.co/R79HC1G/COVID-flow.png" alt="COVID-flow"></a>

# Dane geograficzne (_countries.csv_)
Tabela _countries_ utworzona ręcznie za pomocą skryptu. Uzupełnia informacje o kodach ISO wśród plików, które ich nie zawierają oraz zawiera informacje i regionach i podregionach świata.

Fragment skryptu:

<a href="https://i.ibb.co/ns2BXrM/Countries.png"><img src="https://i.ibb.co/ns2BXrM/Countries.png" alt="Countries"></a>

# Transformacja danych dotyczących wskaźnika rozwoju gospodarczego (HDI) (_HDI.csv_)
Plik pobierany ręcznie.
W trakcie transformacji, pierwsze 5 linii zostaje usunięte. Dane zostają sprawdzone pod kątem prawidłowości (wiersze z danymi dotyczącymi regionów lub grup krajów zostają usunięte, podobnie jak wiersze bez wskaźnika HDI). Nazwy krajów zawierają początkowe spacje, które zostają usunięte w transformacji. Źródło z danymi HDI nie zawiera informacji o kodzie kraju ISO - informacja ta jest dodana za pomocą połączenia z tabelą _countries.csv_ .

Skrypt sprawdzający poprawność danych:

<a href="https://i.ibb.co/bzDNFzZ/HDI-clean.png"><img src="https://i.ibb.co/bzDNFzZ/HDI-clean.png" alt="HDI-clean"></a>

Usunięcie niepoprawnych danych:

<a href="https://i.ibb.co/sq0Q7Zv/HDI-split.png"><img src="https://i.ibb.co/sq0Q7Zv/HDI-split.png" alt="HDI-split" border="0"></a>

Połączenie danych z danymi _countries.csv_:

<a href="https://i.ibb.co/9WKHrFp/HDI-data-flow.png"><img src="https://i.ibb.co/9WKHrFp/HDI-data-flow.png" alt="HDI-data-flow" border="0"></a>

# Transformacja danych dotyczących grypy (_influenza.csv_)

Podobnie jak wskaźnik HDI, dane grypy nie zawierają nazwy kraju w postaci kodu ISO - jest on dodany za pomocą tabeli _countries.csv_. Ponadto dane zostają zawężone o ogólne ilości zachorowań na grypę, bez podziału na szczepy.

Wybrane dane:

<a href="https://i.ibb.co/5YYx7vJ/influenza-cols.png"><img src="https://i.ibb.co/5YYx7vJ/influenza-cols.png" alt="influenza-cols">

Data flow:

<a href="https://i.ibb.co/G70Qksf/influenza-data-flow.png"><img src="https://i.ibb.co/G70Qksf/influenza-data-flow.png" alt="influenza-data-flow" border="0"></a>

# Transformacja danych dotyczących przyczyn śmierci (_no_of_death_by_risk_factor.csv_)

Kolumny danych dotyczących przyczyn śmierci nie są usuwane; kasowane są jedynie rekordy starsze niż 2011 rok, ze względu na szybko zmieniającą się sytuację społeczno-ekonomiczną na świecie.

Data flow:

<a href="https://i.ibb.co/RpV5XGs/Death-reason-2011.png"><img src="https://i.ibb.co/RpV5XGs/Death-reason-2011.png" alt="Death-reason-2011" border="0"></a>

# Transformacja pozostałych wskaźników

Do pozostałych wskaźników zaliczają się:
* Gęstość zaludnienia
* Współczynnik śmiertelności
* Wskaźnik populacji
* Populacja w regionach miejskich
* Turystyka - przyjazdy turystyczne

Wskaźniki pobierane są w formacie _zip_ i rozpakowane - każdy plik zawiera źródło i dwa pliki z metadanymi. Rozpakowane pliki są następnie kolejno sprawdzane - jeżeli zawierają dane dotyczące wskaźnika, zostają poddane transformacjom podanym niżej, a potem usunięte. W przeciwnym wypadku zostają usunięte natychmiast.

Schemat sprawdzania plików:

<a href="https://i.ibb.co/5TMC9V1/indicators-gothroughfiles.png"><img src="https://i.ibb.co/5TMC9V1/indicators-gothroughfiles.png" alt="indicators-gothroughfiles" border="0"></a>

Transformacja tych wskaźników ogranicza się do usunięcia niewłaściwych kodów ISO (kody przypisane do regionów lub grup krajów) oraz wybrania odpowiedniego roku.

Kolumny przekazywane w czasie transformacji:

<a href="https://i.ibb.co/S3Pjf6t/indicators-cols.png"><img src="https://i.ibb.co/S3Pjf6t/indicators-cols.png" alt="indicators-cols" ></a>

Skrypt sprawdzający kody ISO:

<a href="https://i.ibb.co/QFbP13M/Indicators-script.png"><img src="https://i.ibb.co/QFbP13M/Indicators-script.png" alt="Indicators-script" border="0"></a>

Przykładowe data flow wskaźnika:

<a href="https://i.ibb.co/SNfRVmQ/indicators-data-flow.png"><img src="https://i.ibb.co/SNfRVmQ/indicators-data-flow.png" alt="indicators-data-flow"></a>



