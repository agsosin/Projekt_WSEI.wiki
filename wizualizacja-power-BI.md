# Design

Dzięki programowi PowerBI został utworzony pulpit managerski składający się z 4 stron. Każda ze stron zapełniona jest wykresami prezentującymi zestawy danych na temat COVID19 takie jak np. zachorowalność, śmiertelność, ilość zaszczepionych czy ilość testów. Dzięki wykresom możliwe jest porównanie danych geograficznie jak i na linii czasowej. 

Został również utworzony wykres (szerzej zostanie omówiony w zakładce "Przykładowe raporty") prezentujący dane na temat poszczególnych krajów na świecie takich jak np. liczba i zagęszczenie ludności, HDI (Human Development Index) czy procent urbanizacji, które mogą mieć wpływ na rozwój wirusa COVID19.

Strona 1:
![image](https://user-images.githubusercontent.com/48645491/156030518-52de41fc-cb0b-494d-9523-86922a8985cc.png)

Strona 2:
![image](https://user-images.githubusercontent.com/48645491/156030586-fb422579-357c-46fc-97f7-6a3204c5a0c1.png)

Strona 3:
![image](https://user-images.githubusercontent.com/48645491/156030678-d4df12fd-9ce9-497e-9ec3-677feffe7583.png)

Strona 4:
![image](https://user-images.githubusercontent.com/48645491/156030786-cc5ff0a6-02b4-42b5-934d-fd0405408179.png)

W pulpicie managerskim została zastosowana podobna gama kolorystyczna, charakterystyczna dla danego wskaźnika np. każdy kontynent czy rok ma określony kolor. 

![image](https://user-images.githubusercontent.com/48645491/156030974-1f06db46-c8a4-46d3-922a-2f949b749787.png) 
![image](https://user-images.githubusercontent.com/48645491/156031043-9fb9e3b5-cf37-421e-bedc-d60a5941709e.png)


Wykorzystano takie funkcjonalności programu PowerBI jak: 
* wykres kolumnowy grupowany,
* karta,
* karta z wieloma wierszami,
* macierz,
* wykres liniowy i kolumnowy grupowany,
* wykres pierścieniowy,
* mapa,
* wykres punktowy,
* wykres kołowy,
* mapa drzewa,

Niektóre raporty są wielopoziomowe (zostanie to omówione w punkcie "Przykładowe raporty").

# Filtry

Dane są ze sobą połączone relacyjnie dlatego wykresy te są "żywe", współpracują ze sobą czyli jeżeli chcemy uzyskać informacje na temat konkretnego kontynentu wystarczy wybrać to co nas interesuje. Każdy wykres zaprezentuje nam wtedy konkretne dla niego zagadnienia dotyczące wybranego obszaru. Dokładnie tak samo zadziała to jeżeli wybierzemy określony rok czy miesiąc.

![image](https://user-images.githubusercontent.com/48645491/156031326-5ce6d4b3-607b-4603-8d58-20349f457e60.png)


# Przykładowe raporty

**1. Wykres kolumnowy grupowany - Ilość przypadków zachorowania na COVID19 - porównanie lat 2020 i 2021**

![image](https://user-images.githubusercontent.com/48645491/156024646-5504f12b-e9c9-4238-842d-dafa1ad89f00.png)

Raport ten przedstawia ilość przypadków zachorowania na COVID19 z podziałem na poszczególne miesiące w danym roku. Kolor niebieski odpowiada tutaj rokowi 2020 a zielony 2021.  Nad każdą kolumną znajduje się etykieta podająca przybliżona ilość przypadków zachorowania. Dane można tutaj filtrować ze wzgledu na miesiące i lata.

***


**2. Macierz - Zestawienie danych o populacji poszczególnych krajów**

![image](https://user-images.githubusercontent.com/48645491/156023623-3bcb9940-79eb-4de4-b8b8-cb9a0f4a978e.png)
Macierz ta gromadzi dane na temat poszczególnych krajów. Zawarte tutaj są takie informacje jak:
* liczba populacji, 
* procent populacji zamieszkującej miasto, 
* zagęszczenie ludności na km2,
* turystyka międzynarodowa,
* HDI - Human Development Index,
* procent społeczeństwa żyjących w skrajnym ubóstwie,
* procent społeczeństwa starszy niż 70 lat.

Każda kolumna zawiera wskaźniki i gradienty, dzięki którym w łatwy sposób można wychwycić skrajności czy stopień natężenia. Dane zawarte w macierzy można w łatwy sposób sortować w każdej kolumnie dzięki czemu interesujące nas dane są bardziej dostępne. 

Informacje zawarte w macierzy nadają się między innymi jako podstawa do analizy ilości przypadków zachorowania na COVID19 a poziomu rozwoju poszczególnych krajów. 

***

**3. Mapa - Śmiertelność spowodowana COVID19 - porównanie lat 2020 i 2021**

![image](https://user-images.githubusercontent.com/48645491/156023883-34559808-2835-48d0-b151-9eee71c51c51.png)

Mapa świata przedstawiająca śmiertelność spowodowaną wirusem COVD19. Na mapie tej umieszczone są punkty. Ich wielkość zależy od ilości poniesionych śmierci. Są one dwukolorowe - wyjątkowo kolor pomarańczowy przedstawia rok 2020 a kolor żółty rok 2021. 

Mapa jest dynamiczna - można więc swobodnie najechać na najbardziej interesujący nas obszar aby otrzymać bardziej szczegółowe dane:

![image](https://user-images.githubusercontent.com/48645491/156027856-8140d1c0-76e7-4803-b443-9e6ac2bf96b2.png)

***

**4. Wykres punktowy - Zestawienie liczby śmierci do procenta zaszczepionej ludności z podziałem geograficznym i czasowym.**

![image](https://user-images.githubusercontent.com/48645491/156024218-b224fecf-f615-4e25-b377-f76efcfcdb2a.png)

Wykres ten pokazuje zestawienie danych na temat liczby śmierci na poszczególnym kontynencie i w odpowiednim czasie do procentu ludzi zaszczepionych przeciwko COVID19. Każdy kontynent na tym wykresie jest przedstawiony za pomocą punktu, który rośnie zależnie od zwiększenia się procentu osób zaszczepionych. Jeżeli liczba śmierci wzrasta punkt ten podnosi się do góry wzdłuż osi Y. 

Wykres ten jest dynamiczny - za pomocą suwaka można zaobserwować jak zmieniała się tendencja w tej zależności na przestrzeni roku. Jesteśmy też w stanie zaobserwować "ślad" zmiany dla konkretnego kontynentu dzięki wykresowi liniowemu i historycznej pozycji punktu:

![image](https://user-images.githubusercontent.com/48645491/156029583-97dc2509-c69e-4e75-a78b-737d3a0a8a87.png)

Dodatkowo wykres ten jest wielopoziomowy więc jeżeli jesteśmy zainteresowani tym jak przedstawiała się sytuacja dla poszczególnych krajów możemy wejść poziom głębiej:

![image](https://user-images.githubusercontent.com/48645491/156030198-d775fa1b-9c15-4b52-baef-9a4bbaaabecc.png)

Po najechaniu na każdy z punktów wyświetlą nam się szczegółowe informacje na przedstawione tematy.
