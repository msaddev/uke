# Opis struktury pliku rejestru UKE - Arkusz: Warunki wykorzystania

Poniższa lista zawiera nazwy kolumn oraz ich opisy techniczne dla arkusza "Warunki wykorzystania" z pliku rejestru pozwoleń radiowych.

| Nazwa kolumny | Opis |
| :--- | :--- |
| **Nr alternatywny** | Unikalny numer identyfikacyjny pozwolenia/wpisu w bazie danych UKE. W formacie w formacie REJ/nr_operatora/nr_alternatywny_wniosku/nr_modyfikacji/rok_wniosku |
| **Numer operatora** | Numer operatora. 1 - Polkomtel, 4 - P4 (Play), 14 - Orange (tylko Orange), 15 - Orange (+ T-Mobile w ramach N), 2 - T-Mobile (tylko T-Mobile), 11 - T-Mobile (+ Orange w ramach N),  |
| **Data wniosku operatora** | Data, w której operator złożył wniosek o wydanie lub zmianę pozwolenia radiowego. |
| **Nr alternatywny wniosku** | Dodatkowy lub systemowy numer identyfikacyjny wniosku. |
| **Nr modyfikacji** | Numer kolejny wersji pozwolenia (wskazuje na historię zmian/aktualizacji dla danej stacji). |
| **Rodzaj wniosku** | Typ procedury administracyjnej (np. „N” – nowa, „Z” – zmiana). |
| **Id stacji** | Unikalny identyfikator stacji bazowej (często numer ID obiektu w sieci operatora). |
| **Nazwa stacji** | Nazwa kodowa stacji, zazwyczaj zawierająca nazwę miejscowości i numer ID. |
| **Miejscowość** | Nazwa miejscowości, w której zlokalizowana jest stacja. |
| **Ulica** | Nazwa ulicy lokalizacji stacji. |
| **Nr domu** | Numer budynku/posesji lokalizacji stacji. |
| **Dodatkowy opis lokalizacji** | Szczegóły ułatwiające lokalizację (np. numer działki), gdy brak dokładnego adresu. |
| **Dł geogr.** | Długość geograficzna lokalizacji anteny (w stopniach dziesiętnych). |
| **Szer. geogr.** | Szerokość geograficzna lokalizacji anteny (w stopniach dziesiętnych). |
| **H terenu** | Wysokość terenu w miejscu posadowienia stacji (m n.p.m.). |
| **AAS** | (Active Antenna System) Informacja o zastosowaniu systemu anten aktywnych. |
| **NCC** | (Network Colour Code) Kod koloru sieci lub inny parametr identyfikacyjny sieci radiowej. |
| **LAC** | (Location Area Code) Kod obszaru lokalizacji. |
| **MNC** | (Mobile Network Code) Kod sieci komórkowej identyfikujący operatora. |
| **Kod GUS** | Kod terytorialny miejscowości według rejestru Głównego Urzędu Statystycznego (TERYT). |
| **Rodzaj systemu komórki** | Technologia radiowa, w której pracuje dana komórka (np. LTE, 5G, UMTS). |
| **Typ komórki** | Oznaczenie typu komórki (np. W – wewnętrzna, Z – zewnętrzna). |
| **H anteny** | Wysokość zawieszenia środka elektrycznego anteny nad poziomem terenu (w metrach). |
| **Polaryzacja** | Rodzaj polaryzacji fali elektromagnetycznej (np. V, H, X, M). |
| **ERP** | (Effective Radiated Power) Efektywna moc wypromieniowana (w watach lub dBW, zależnie od zapisu). |
| **DSB** | Parametr techniczny, często związany z przesunięciem częstotliwości lub specyficznym kodowaniem sygnału. |
| **Chka poz** | Kod lub nazwa charakterystyki promieniowania anteny w płaszczyźnie poziomej. |
| **Chka pion** | Kod lub nazwa charakterystyki promieniowania anteny w płaszczyźnie pionowej. |
| **Azymut** | Kąt ustawienia anteny względem północy (w stopniach), określający kierunek głównej wiązki promieniowania. 0 - północ |
| **Elewacja** | Kąt pochylenia wiązki (tilt), może obejmować pochylenie mechaniczne i elektryczne. |
| **Dl geogr. śr.** | Długość geograficzna środka obszaru pokrywanego przez sektor. |
| **Szer. geogr. śr.** | Szerokość geograficzna obszaru pokrywanego przez sektor. |
| **R obszaru** | Promień obszaru obsługi sektora (w kilometrach). |
| **Urządzenia** | Wykaz typów i modeli urządzeń nadawczych (modułów radiowych) zainstalowanych na stacji. |
| **Dane kanału (P) lub lub dane zakresu (Z)** | Określa, czy kolejne pola zawierają konkretny kanał radiowy (P) czy zakres częstotliwości (Z). Pola następujące po tej kolumnie (często bez nagłówków w pliku CSV) zawierają szczegółowe wartości częstotliwości (np. f_start, f_stop). Z,703.0,708.0,758.0,763.0,705.5,760.5,N - częstotliwości 703-708 (up) i 758-763 (down) i środki 705.5 i 760.5. W przypadku GSM są podawane dozwolone kanały |
