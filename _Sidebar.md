# Dokumentacja systemu BI
1. [Podsumowanie][struktura]
    * [Najważniejsze informacje][info]
    * [Podsumowanie raportu][raport]
2. [Źródła danych][Zrodla]
    * [Finalne źródła danych][dane-zrodla]
    * [Informacje w raporcie][info-raport]
3. [Transformacja danych][transform]
    * [Dane COVID][transcovid]
    * [Dane geograficzne][transkraje]
    * [Wskaźnik HDI][transhdi]
    * [Dane dot. grypy][transgrypa]
    * [Dane dot. przyczyn śmierci][transdf]
    * [Pozostałe wskaźniki][transinne]
3. [Struktura bazodanowa][struktura-bd]
    * [Struktura plików][strplikow]
    * [Częstotliwość odświeżania danych][refresh]
    * [Deployment][deployment]
4. [Wizualizacja Power BI][powerBI]
    * [Design][design]
    * [Filtry][filtry]
    * [Przykładowe raporty][raporty]
5. [Dokumentacja techniczna][dok-tech]<br>
    * [Wymagania][wym-kon]
    * [Konstrukcja projektu][kon-proj]
7. [User manual][usermanual]<br>
   * [Wymagania][Wymagania]
   * [Przygotowanie lokalizacji danych][Lokalizacja]
     * [Pobranie danych dot. śmierci z podziałem na ryzyka][Death]
     * [Pobranie danych dot. zachorowalności na grypę][influenza]
     * [Pobranie danych dot. HDI][hdi]
   * [Pierwsze uruchomienie][firstuse]
   * [Połączenie z Power BI][Power-BI]
8. [Słownik][slownik]<br>
9. [Metryka dokumentu][metryka]<br>
    * [Historia zmian][historia]<br>
    * [Aktualizacje i przeglądy dokumentu][aktualizacje]<br>

[slownik]: https://github.com/agsosin/Projekt_WSEI/wiki/slownik
[struktura]: https://github.com/agsosin/Projekt_WSEI/wiki/Podsumowanie
[info]: https://github.com/agsosin/Projekt_WSEI/wiki/Podsumowanie#podsumowanie-najważniejszych-informacji
[raport]: https://github.com/agsosin/Projekt_WSEI/wiki/Podsumowanie#podsumowanie-raportu
[strplikow]: https://github.com/agsosin/Projekt_WSEI/wiki/struktura-bazodanowa#struktura-plik%C3%B3w
[refresh]: https://github.com/agsosin/Projekt_WSEI/wiki/Struktura-bazodanowa#cz%C4%99stotliwo%C5%9B%C4%87-od%C5%9Bwie%C5%BCania-danych
[zrodla]: https://github.com/agsosin/Projekt_WSEI/wiki/zrodla
[dane-zrodla]: https://github.com/agsosin/Projekt_WSEI/wiki/zrodla#finalne-źródła-danych
[info-raport]: https://github.com/agsosin/Projekt_WSEI/wiki/zrodla#informacje-w-raporcie
[metrics]: https://github.com/agsosin/Projekt_WSEI/wiki/zrodla#metryki-i-wska%C5%BAniki
[Power-Bi]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#4-po%C5%82%C4%85czenie-z-power-bi
[transform]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych
[transcovid]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych#transformacja-danych-covid-covidcsv
[transkraje]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych#dane-geograficzne-countriescsv
[transhdi]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych#transformacja-danych-dotycz%C4%85cych-wska%C5%BAnika-rozwoju-gospodarczego-hdi-hdicsv
[transgrypa]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych#transformacja-danych-dotycz%C4%85cych-grypy-influenzacsv
[transdf]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych#transformacja-danych-dotycz%C4%85cych-przyczyn-%C5%9Bmierci-no_of_death_by_risk_factorcsv
[transinne]: https://github.com/agsosin/Projekt_WSEI/wiki/transformacja-danych#transformacja-pozosta%C5%82ych-wska%C5%BAnik%C3%B3w

[usermanual]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual
[Wymagania]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#1-wymagania1
[Lokalizacja]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#2-przygotowanie-lokalizacji-danych
[Death]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#death
[influenza]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#influenza
[hdi]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#HDI
[firstuse]: https://github.com/agsosin/Projekt_WSEI/wiki/User-manual#3-pierwsze-uruchomienie
[PowerBI]: https://github.com/agsosin/Projekt_WSEI/wiki/Wizualizacja-danych-w-programie-PowerBI


[historia]: https://github.com/agsosin/Projekt_WSEI/wiki/metryka#historia-zmian
[aktualizacje]: https://github.com/agsosin/Projekt_WSEI/wiki/metryka#aktualizacje-i-przegl%C4%85dy-dokumentu
[struktura-bd]: https://github.com/agsosin/Projekt_WSEI/wiki/struktura-bazodanowa

[dok-tech]: https://github.com/agsosin/Projekt_WSEI/wiki/dokumentacja-techniczna
[dok-sus]: https://github.com/agsosin/Projekt_WSEI/wiki/doc-review/doc-sus
[metryka]: https://github.com/agsosin/Projekt_WSEI/wiki/metryka
[deployment]: https://github.com/agsosin/Projekt_WSEI/wiki/Struktura-bazodanowa#deployment

[design]: https://github.com/agsosin/Projekt_WSEI/wiki/Wizualizacja-danych-w-programie-PowerBI#design
[filtry]: https://github.com/agsosin/Projekt_WSEI/wiki/Wizualizacja-danych-w-programie-PowerBI#filtry
[raporty]: https://github.com/agsosin/Projekt_WSEI/wiki/Wizualizacja-danych-w-programie-PowerBI#przyk%C5%82adowe-raporty

[wym-kon]: https://github.com/agsosin/Projekt_WSEI/wiki/dokumentacja-techniczna#wymagania-techniczne-oprogramowania-wykorzystanego-podczas-pracy-nad-projektem
[kon-proj]: https://github.com/agsosin/Projekt_WSEI/wiki/dokumentacja-techniczna#konstrukcja-projektu