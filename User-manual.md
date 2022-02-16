# 1. Wymagania<sup>1</sup>.

  1. Upewnij się, że na Twoim komputerze zainstalowana jest instancja _SQl server_ 
     * W oknie wyszukiwania wpisz _SQL server_
     * Jeżeli nie widzisz instancji _SQL server_, zainstaluj ją zgodnie z instrukcją dostępną [tutaj](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb?view=sql-server-ver15)<br>
     <b>Uwaga:</b> instancja _SQL server_ musi być ustawiona na logowanie metodą _Windows Authentication_
  2. Upewnij się, że na Twoim komputerze zainstalowany jest _SQL Server Integration Services_ 
     * Wejdź do panelu sterowania (_control panel_)
     * Sprawdź, czy w programach znajduje się _Microsoft SQL Server Integration Services Project_
     * Jeżeli _control panel_ nie wyświetla takiego narzędzia, zainstaluj je zgodnie z instrukcją dostępną [tutaj](https://docs.microsoft.com/en-us/sql/integration-services/install-windows/install-integration-services?view=sql-server-ver15)
  3. Upewnij się, że na Twoim komputerze zainstalowany jest _Power BI_ 
     * W pasek wyszukiwania wpisz _Power BI_
     * Jeżeli _Power BI_ nie jest wyświetlone jako aplikacja, zainstaluj ją zgodnie z instrukcją dostępną [tutaj](https://powerbi.microsoft.com/pl-pl/downloads/)

<sup>1</sup> Kroki mogą wymagać wsparcia ze strony IT.

# 2. Przygotowanie lokalizacji danych
  1.  Wyznacz na komputerze miejsce robocze (folder); ważne by miało przynajmniej kilka MegaBajtów.
  2.  Wewnątrz wybranego folderu stwórz dwa podfoldery o nazwach:
      * Pliki_plaskie
      * Pobrane
<img src="https://i.ibb.co/zJZsH43/Struktura-folderu.png" height="150">

  3. Pobierz pliki z poniższych lokalizacji i zapisz je w folderze _Pobrane_, utworzonym w punkcie 1.1. Nie zmieniaj nazwy pobranych plików.
     * <a name="death">[Liczba śmierci z podziałem na czynniki ryzyka](https://ourworldindata.org/grapher/number-of-deaths-by-risk-factor?country=~OWID_WRL)</a>
       * Kliknij przycisk _DOWNLOAD_ poniżej grafu

         <img src="https://i.ibb.co/Z6cvMT2/Download-przyczyny.png" height="100">

       * Wybierz opcję _FULL DATA CSV_ i ponownie kliknij _DOWNLOAD_ 

         <img src="https://i.ibb.co/QrR3DXR/Download-csv-przyczyny.png" height="130">

       * Zapisz plik w folderze _Pobrane_; nie zmieniaj nazwy pliku

         <img src="https://i.ibb.co/Cms2rKv/Zapisz-przyczyny.png" alt="Zapisz-przyczyny" height="200">

     * <a name="influenza">[Dane dotyczące zachorowalności na grypę](https://www.kaggle.com/lachmann12/weekly-influenza-reports-by-country)</a>
         * Pobierz plik klikając ikonę _download_

           <img src="https://i.ibb.co/bQb00VC/Influenza-download.png" height="150">

         * Jeżeli nie jesteś zalogowany w platformie Kaggle, zostaniesz przekierowany na stronę logowania / rejestracji. Wybierz dogodną dla siebie metodę dostępu do platformy. Po zalogowaniu do platformy wciśnij ponownie ikonę _download_

           <img src="https://i.ibb.co/zJQXQmw/Influenza-account.png" height="220">

         * Zapisz plik w folderze _Pobrane_, nie zmieniając nazwy pliku

           <img src="https://i.ibb.co/bQb00VC/Influenza-download.png" height="150">

     * <a name="HDI">[Wskaźnik rozwoju społecznego (HDI)](http://hdr.undp.org/en/indicators/137506)<a>

         * Kliknij przycisk _download data_ w prawym górnym rogu

        <img src="https://i.ibb.co/fXNhmgd/HDI-download.png" height="100">

         * Zapisz plik w folderze _Pobrane_, nie zmieniając nazwy pliku

         <img src="https://i.ibb.co/5YHM216/HDI-zapisz.png" height="200">

          <br><b>Uwaga:</b> jeżeli któryś z plików nie będzie pobrany, program wyświetli informację.


# 3. Pierwsze uruchomienie
  1. Uruchom Visual Studio
     * Ze strony [projektu](https://github.com/agsosin/Projekt_WSEI) pobierz folder _paczki_robaczki_
     * Uruchom program _Visual Studio_ jako administrator (opcja wyświetla się po kliknięciu prawym przyciskiem myszy)

       <img src="https://i.ibb.co/BBndn92/VS-administrator.png" height="200">

     * Użyj ścieżki _File_ -> _Open_ -> _Project/Solution..._

       <img src="https://i.ibb.co/Y3N5HkP/Open-solution.png" height="125">

     * Z folderu pobranego w kroku 3.1. wybierz plik _paczki_robaczki.sln_ i kliknij _Open_

  2. Zaktualizuj zmienne
     * W _Solution Explorer_ kliknij dwukrotnie lewym przyciskiem myszy na _Project.params. 
       * W miejsce wartości zmiennej _FiPath_ miejsce robocze wyznaczone w punkcie 2.1 (folder główny) - zrobisz to klikając lewym przyciskiem myszy w obecne _value_

       <img src="https://i.ibb.co/VpZq9kK/Foldery.png" height="200">

       * W miejsce wartości zmiennej _SQL_Server_Name_ wpisz nazwę swojego serwera SQL. Jest to ta sama nazwa, która wyświetla się przy uruchomieniu _SQL Server Management Studio_
 
         <img src="https://i.ibb.co/KXYKyTQ/SQL-Server-Management-Studio.png" height="250">

       * W miejsce wartości zmiennej _Database_ wpisz nazwę bazy danych, która zostanie utworzona przez projekt. 
         <br><b>Uwaga:</b> Pierwsze uruchomienie spowoduje usunięcie bazy, jeżeli taka istnieje, oraz zastąpienie jej plikami związanymi z projektem. Upewnij się, że wartość zmiennej _Database_ nie przedstawia jednej z już istniejących w SSMS baz danych.

  3. Uruchom _SQL Server Management Studio_ (SSMS) i utwórz _Integration Services Catalog_ zgodnie z instrukcją umieszczoną [tutaj](https://docs.microsoft.com/en-us/sql/integration-services/catalog/ssis-catalog?view=sql-server-ver15).   

  4. Zamknij SSMS.

  5. Uruchom ponownie _Visual Studio_, jak opisano w kroku 3.1.

  6. Uruchom projekt, zaczynając od paczki _Execute in order_ (oznaczona jako _Startup Object_).

  
# 4. Połączenie z Power BI

Poniższe kroki powinny być wykonane dopiero **po** pierwszym uruchomieniu projektu SSIS.

  1. Uruchom Power BI.

  2. Przejdź do _File -> Get data -> SQL Server Database_

<a href="https://i.ibb.co/QCrTY9K/Power-BI-connect-SQL.png"><img src="https://i.ibb.co/QCrTY9K/Power-BI-connect-SQL.png" alt="Power-BI-connect-SQL" height="200"></a>

  3. Uzupełnij dane SQL Server datababase zgodnie z danymi podanymi w projekcie SSIS w poprzednim rozdziale.

<a href="https://i.ibb.co/3fhhVGq/Power-BI-insert.png"><img src="https://i.ibb.co/3fhhVGq/Power-BI-insert.png" alt="Power-BI-insert"></a>

<a href="https://i.ibb.co/t8Th7Jt/Power-BI-project-parameters.png"><img src="https://i.ibb.co/t8Th7Jt/Power-BI-project-parameters.png" alt="Power-BI-project-parameters"></a>

   4. Zaznacz wszystkie tabele i naciśnij _Load_

<a href="https://i.ibb.co/1f8T2x4/Power-BI-nawigator.png"><img src="https://i.ibb.co/1f8T2x4/Power-BI-nawigator.png" alt="Power-BI-nawigator" height="200"></a>

   5. Baza została załadowana.

<a href="https://i.ibb.co/m84PBhN/Power-BI-DB.png"><img src="https://i.ibb.co/m84PBhN/Power-BI-DB.png" alt="Power-BI-DB" height="200"></a>


# 5. Odświeżenie danych

[Wymaga uzupełnienia po zakończeniu projektu]