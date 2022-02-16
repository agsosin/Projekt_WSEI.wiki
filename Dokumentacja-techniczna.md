# Wymagania techniczne oprogramowania wykorzystanego podczas pracy nad projektem
## SQL Server 2019Edition
### Wymagania sprzętowe:
* SQL Server wymaga co najmniej 6 GB dostępnego miejsca na dysku twardym.
* Wymagania dotyczące miejsca na dysku będą się różnić w zależności od instalowanych składników programu SQL Server.
* Monitor Super-VGA (800x600) lub wyższa rozdzielczość
* Minimalna szybkość procesora: x64 Procesor: 1,4 GHz
* Typ procesora Procesor x64: AMD Opteron, AMD Athlon 64, Intel Xeon z obsługą Intel EM64T, Intel Pentium IV z obsługą EM64T

### Wymagania systemowe:
* System operacyjny Windows 10 TH1 1507 lub nowszy
* Minimalne systemy operacyjne obejmują minimalną platformę .NET

## Microsoft Power BI
### Minimalne wymagania sprzętowe
* Windows 7 / Windows Server 2008 R2 lub nowszy
* .NET 4,5
* Internet Explorer 9 lub nowszy
* Pamięć (RAM): co najmniej 1 GB dostępnego, zalecane 1,5 GB lub więcej
* Wyświetlacz: co najmniej 1440×900 lub 1600×900 (16:9)
* Procesor: zalecany 1 gigaherc (GHz) lub szybszy procesor x86 lub x64-bit.

## Visual Studio 2019
### Minimalne wymagania sprzętowe

* Windows 7 / Windows Server 2012 R2 lub nowszy
* Procesor 1,8 GHz lub szybszy (zalecany czterordzeniowy lub lepszy).
* 2 GB pamięci RAM; zalecane 8 GB pamięci RAM (co najmniej 2,5 GB w przypadku uruchamiania na maszynie wirtualnej).
* Miejsce na dysku twardym: minimalnie 800 MB, a maksymalnie 210 GB dostępnego miejsca (w zależności od instalowanych funkcji); typowe instalacje wymagają 20–50 GB wolnego miejsca.
* Szybkość dysku twardego: aby zwiększyć wydajność, system Windows i program Visual Studio należy zainstalować na dysku półprzewodnikowym (SSD).
* Karta wideo obsługująca rozdzielczość ekranu co najmniej 720p (1280 x 720); program Visual Studio będzie działać najlepiej przy rozdzielczości WXGA (1366 x 768) lub wyższej.

# Konstrukcja projektu

Projekt SSIS składa się z dwóch części - część obejmująca zadania _extract / transform_ oraz _transform / load_.
Schemat pierwszej części projektu przedstawiony jest na rysunku 1.

Rys. 1:
<a href="https://i.ibb.co/261DD0P/Extract-and-Transform.png"><img src="https://i.ibb.co/261DD0P/Extract-and-Transform.png" alt="Extract-and-Transform"></a>
