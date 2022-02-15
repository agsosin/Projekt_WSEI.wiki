Pliki pobierane z Internetu są zapisywane w obrębie lokalizacji dysku wskazanej przez użytkownika w punkcie "przygotowanie lokalizacji" manuala.

# Przetworzenie danych COVID (_COVID.csv_)
Transformacja pliku z danymi o COVID ogranicza się do usunięcia danych podsumowujących poszczególny region (kod kraju ISO nie występuje w trzyznakowej postaci) oraz usunięcia kolumn, które dostarczają niewielką (poniżej 20% istniejących wartości) ilość danych.

Usunięte kolumny:

<a href="https://i.ibb.co/rFT5Tw2/COVID-deleted.png"><img src="https://i.ibb.co/rFT5Tw2/COVID-deleted.png" alt="COVID-deleted"></a>

Ograniczenie błędnych ISO:

<a href="https://i.ibb.co/6ynVrYx/COVID-ISO.png"><img src="https://i.ibb.co/6ynVrYx/COVID-ISO.png" alt="COVID-ISO"></a>

Data flow:

<a href="https://i.ibb.co/R79HC1G/COVID-flow.png"><img src="https://i.ibb.co/R79HC1G/COVID-flow.png" alt="COVID-flow"></a>

# Lista krajów (_countries.csv_)
Tabela utworzona ręcznie za pomocą skryptu. Uzupełnia informacje o kodach ISO wśród plików, które ich nie zawierają oraz zawiera informacje i regionach i podregionach świata.

Fragment skryptu:

<a href="https://i.ibb.co/ns2BXrM/Countries.png"><img src="https://i.ibb.co/ns2BXrM/Countries.png" alt="Countries"></a>

# Przetworzenie danych dotyczących wskaźnika rozwoju gospodarczego (HDI) (_Human Development Index (HDI).csv_)
Plik pobierany ręcznie.
W trakcie transformacji, pierwsze 5 linii zostaje usunięte. Dane zostają sprawdzone pod kątem prawidłowości (wiersze z danymi dotyczącymi regionów lub grup krajów zostają usunięte, podobnie jak wiersze bez wskaźnika HDI). Nazwy krajów zawierają początkowe spacje, które zostają usunięte w transformacji. Źródło z danymi HDI nie zawiera informacji o kodzie kraju ISO - informacja ta jest dodana za pomocą połączenia z tabelą _countries.csv_ .

Skrypt sprawdzający poprawność danych:

<a href="https://i.ibb.co/bzDNFzZ/HDI-clean.png"><img src="https://i.ibb.co/bzDNFzZ/HDI-clean.png" alt="HDI-clean"></a>

Usunięcie niepoprawnych danych:

<a href="https://i.ibb.co/sq0Q7Zv/HDI-split.png"><img src="https://i.ibb.co/sq0Q7Zv/HDI-split.png" alt="HDI-split" border="0"></a>

Połączenie danych z danymi _countries.csv_:

<a href="https://i.ibb.co/9WKHrFp/HDI-data-flow.png"><img src="https://i.ibb.co/9WKHrFp/HDI-data-flow.png" alt="HDI-data-flow" border="0"></a>

# Dane dotyczące grypy (_influenza.csv_)

Podobnie jak wskaźnik HDI, dane grypy nie zawierają nazwy kraju w postaci kodu ISO - jest on dodany za pomocą tabeli _countries.csv_. Ponadto dane zostają zawężone o ogólne ilości zachorowań na grypę, bez podziału na szczepy.

Wybrane dane:

<a href="https://i.ibb.co/5YYx7vJ/influenza-cols.png"><img src="https://i.ibb.co/5YYx7vJ/influenza-cols.png" alt="influenza-cols">

Data flow:
<a href="https://i.ibb.co/G70Qksf/influenza-data-flow.png"><img src="https://i.ibb.co/G70Qksf/influenza-data-flow.png" alt="influenza-data-flow" border="0"></a>

# Dane dotyczące przyczyn śmierci




