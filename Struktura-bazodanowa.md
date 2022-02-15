# Struktura plików
Baza składa się z 10 plików - 9 pobranych z zewnętrznych źródeł oraz 1 utworzony na potrzeby bazy.

Struktura połączeń przedstawiona jest na pliku poniżej:

<a href="https://i.imgur.com/GWVY7n2.png/">
         <img alt="struktura bazy" src="https://i.imgur.com/GWVY7n2.png"
         height="250"></a>

Wspólną wartością dla wszystkich tabel jest trzyznakowy kod ISO reprezentujący dane kraju.



# Częstotliwość odświeżania danych
Z wyjątkiem tabeli dotyczącej danych COVID, tabele odświeżane są jednorazowo, przy pierwszym uruchomieniu bazy.
Trzy spośród plików muszą zostać pobrane ręcznie przez użytkownika, jak to opisano w manualu.

Dane dotyczące COVID procesowane są w okresach cotygodniowych. Ze względu na zmienność danych i poprawki wprowadzane z tygodnia na tydzień, dane aktualizowane są poprzez usunięcie i ponowne załadowanie danych w konkretnej tabeli.

Dane dotyczące wykorzystanych wskaźników dotyczą ostatniego roku, w którym dane były kompletne w przynajmniej 75%. Dla danych użytych podczas tworzenia projektu były to odpowiednio:
* Rok 2020 dla gęstości zaludnienia
* Rok 2019 dla współczynnika śmiertelności
* Rok 2020 dla ogółu zaludnienia
* Rok 2020 dla populacji miejskiej
* Rok 2018 dla przyjazdów turystycznych
* Rok 2019 dla wskaźnika rozwoju społeczno-gospodarczego (HDI)

Dane dotyczące śmierci z podziałem na czynniki ryzyka są ograniczone z dołu (po 2010 roku).