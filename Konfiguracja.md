Instrukcja pokazuje krok po kroku jak prawidłowo przeprowadzić instalację sklepu.

## 1. Pobieranie

1. Wchodzimy na stronę [repozytorium częsci webowej](https://github.com/gammerce/sklep-sms/releases) i pobieramy plik <strong>build.zip</strong>
2. W zależności od silnika serwera, który konfigurujemy, wchodzimy do repozytorium [amxmodx](https://github.com/gammerce/plugin-amxmodx/releases) lub [sourcemod](https://github.com/gammerce/plugin-sourcemod/releases). Pobieramy plik dla odpowiedniej wersji silnika np. **sourcemod-1.9.0.zip**

## 2. Instalacja / Wgrywanie - Web
1. Wypakowujemy archiwum **build.zip** i wgrywamy wszystkie pliki na FTP naszego strony WWW.
2. Ustawiamy odpowiednim folderom uprawnienia do zapisu / edycji. *( chmod `777` lub `755` )*.
3. Odpalamy przeglądarkę i przechodzimy pod adres sklepu.
4. Naszym oczom ukaże się instalator. Wypełniamy wszystkie pola i klikamy przycisk **Instaluj**.
5. Przechodzimy na stronę sklepu.

## 3. Instalacja / Wgrywanie - Serwer
1. Wypakowujemy archiwum **zip** i wgrywamy wszystkie pliki na FTP naszego serwera.
2. Następnie postępujemy według poniższych instrukcji, zależnie od tego na jaki serwer wgrywamy sklep
    1. [AMX Mod X](https://github.com/gammerce/plugin-amxmodx/wiki/Konfiguracja-pluginu)
    2. [SOURCEMOD](https://github.com/gammerce/plugin-sourcemod/wiki/Konfiguracja-pluginu)
3. Jeżeli korzystasz z DirectAdmin lub CPanel pamiętaj, że musisz dodać IP serwera, aby można się z niego było łączyć z bazą danych.
        
        W celu dodania dostępu do bazy danych z zewnętrznych hostów należy zalogować sie do Directadmin, a następnie:
        
        Zarządzanie MySQL --> Klikamy na nazwę bazy
        W tabelce "Dostęp z hostów" wpisujemy IP serwera z ktorego się łaczymy. Możemy też wpisać "%", aby zezwolić na łączenie się ze wszystkich adresów IP.
        Klikamy "Dodaj Host".

## 4. Konfiguracja
1. Włączamy stronę z naszym nowozainstalowanym sklepem, logujemy się wpisując dane podane podczas instalacji. Po prawej stronie klikamy **Panel Admina**. Po załadowaniu się strony logujemy się ponownie. Po zalogowaniu klikamy po lewej stronie zakładkę **Ustawienia Sklepu**.
2. Wszystko ustawiamy wedle uznania. Bardzo ważne jest, aby podać prawidłowy **adres sklepu** ! Bez tego sklep nie będzie funkcjonował prawidłowo !
3. Przechodzimy do zakładki **Metody Płatności** i edytujemy interesujące nas płatności. *( [Jak znaleźć API w konkretnych](https://github.com/gammerce/sklep-sms/wiki/FAQ#jak-znale%C5%BA%C4%87-api-w-konkretnych-serwisach) pkt. 7 )*
4. Aby skrypt działał na serwerze, należy dodać jego dane w zakładce *Serwery*.
5. W zakładce **Taryfy**, pole **prowizja** oznacza koszt przy płatności za pomocą przelewu.  
Lista taryf: [Która taryfa odpowiada jakiej kwocie SMS? A także jakie taryfy są obsługiwane przez konkretne serwisy płatności?](https://github.com/gammerce/sklep-sms/wiki/FAQ#kt%C3%B3ra-taryfa-odpowiada-jakiej-kwocie-sms-a-tak%C5%BCe-jakie-taryfy-s%C4%85-obs%C5%82ugiwane-przez-konkretne-serwisy-p%C5%82atno%C5%9Bci)
6. W zakładce **Cennik** podajemy ceny poszczególnych usług, ich ilość oraz na których serwerach dana cena ma obowiązywać.

## 5. Reszta
1. Do prawidłowego funkcjonowania sklep wymaga dodania zadania do cronjob'a. Będziemy do tego potrzebować kod wygenerowany podczas instalacji. Wchodzimy do bazy danych, następnie do tabeli **ss_settings**. Szukamy wiersza z wartością kolumny key `random_key`. Kopiujemy zawartość kolumny `value`. Do cronjoba dodajemy następujące polecenie
    ```bash
    /usr/bin/wget -O /dev/null http://adres_sklepu.pl/cron?key=zwartosc_kolumny_value
    ```
    Zadanie najlepiej ustawić na wykonywanie się co **10 minut**.

2. Przed oddaniem sklepu do użytku warto wyedytować zakładkę **Regulamin** oraz **Kontakt**. W tym celu należy na serwerze FTP wejść do folderu `themes/default` i znaleźć odpowiednio pliki `regulations_desc.html` oraz `contact.html`.

## 6. Konfiguracja modułów płatności
W celu skonfigurowania modułu płatności należy przejść do zakładki **Metody płatności** w PA sklepu SMS, a następnie nacisnąć przycisk **Edytuj** przy danej płatności.
1. [CashBill](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-CashBill)
2. [Transferuj](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-Transferuj)
3. [MicroSMS](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-MicroSMS)
4. [SimPay](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-SimPay)
