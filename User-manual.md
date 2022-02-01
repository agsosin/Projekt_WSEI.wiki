# 1. Wymagania<sup>1</sup>.

  1. Upewnij się, że na Twoim komputerze zainstalowana jest instancja _SQl server_ 
     * W oknie wyszukiwania wpisz _SQL server_
     * Jeżeli nie widzisz instancji _SQL server_, zainstaluj ją zgodnie z instrukcją dostępną [tutaj](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb?view=sql-server-ver15)
     Uwaga: instancja _SQL server_ musi być ustawiona na logowanie metodą _Windows Authentication_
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

     Uwaga: jeżeli któryś z plików nie będzie pobrany, program wyświetli informację.


# 3. Pierwsze uruchomienie
  1. Uruchom Visual Studio
     * Ze strony [projektu](https://github.com/agsosin/Projekt_WSEI) pobierz folder _paczki_robaczki_
     * Uruchom program _Visual Studio_ jako administrator (opcja wyświetla się po kliknięciu prawym przyciskiem myszy)

       <img src="https://i.ibb.co/BBndn92/VS-administrator.png" height="200">

     * Użyj ścieżki _File_ -> _Open_ -> _Project/Solution..._

       <img src="https://i.ibb.co/Y3N5HkP/Open-solution.png" height="125">

     * Z folderu pobranego w kroku 3.1. wybierz plik _paczki_robaczki.sln_ i kliknij _Open_

  1. Zaktualizuj zmienne
     * W _solution explorer_ -> _Connection Managers_ najedź myszką na _Your SQL server.conmgr_ . Naciśnij prawym przyciskiem myszy i wybierz _Open_
      
       <img src="https://i.ibb.co/nrZQSDF/SQL-server-open.png" height="200">

     * Zmień nazwę serwera na własną i kliknij _OK_

       <img src="https://i.ibb.co/WghmFFx/Change-server-name.png" height="200">
        
       Jest to ta sama nazwa, która wyświetla się przy uruchomieniu SQL Server Management Studio
       
       <img src="https://i.ibb.co/2N3kMcf/SQL-Server-Management-Studio.png" height="200">

     * W _Solution Explorer_ kliknij dwukrotnie lewym przyciskiem myszy na _Project.params. Następnie zmień wartość FiPath miejsce robocze wyznaczone w punkcie 2.1 (folder główny) - zrobisz to klikając lewym przyciskiem myszy w obecne _value_

       <img src="https://i.ibb.co/VpZq9kK/Foldery.png" height="200">


# 4. Połączenie z Power BI

# 5. Odświeżenie danych
