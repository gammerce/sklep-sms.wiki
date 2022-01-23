Pamiętaj, że możliwe jest skorzystanie z licencji [cloud](https://sklep-sms.pl/#cloud), gdzie cały proces konfiguracji jest robiony za ciebie.

***


Instrukcja pokazuje krok po kroku jak prawidłowo przeprowadzić instalację sklepu.

## 1. Pobieranie

1. Wchodzimy na stronę [repozytorium częsci webowej](https://github.com/gammerce/sklep-sms/releases) i pobieramy plik zgodnie z wersją PHP, którą mamy na serwerze.

2. W zależności od silnika serwera, który konfigurujemy, wchodzimy do repozytorium [AMX Mod X](https://github.com/gammerce/plugin-amxmodx/releases) lub [SOURCEMOD](https://github.com/gammerce/plugin-sourcemod/releases). Pobieramy plik dla odpowiedniej platformy np. **sourcemod-1.9.0.zip**

## 2. Instalacja / Wgrywanie - Web
1. Do prawidłowego działania sklepu potrzebny jest hosting z apache2. W przypadku korzystania z nginx wymagane jest dodanie odpowiedniego pliku konfiguracyjnego ([przykład](https://github.com/gammerce/sklep-sms/blob/master/docker/vhost.conf))
2. Wypakowujemy archiwum **build.zip** i wgrywamy wszystkie pliki na FTP naszej strony WWW.
3. Ustawiamy odpowiednim folderom uprawnienia do zapisu/edycji. (chmod `777` lub `755`).
4. Odpalamy przeglądarkę i przechodzimy pod adres sklepu.
5. Naszym oczom ukaże się instalator. Wypełniamy wszystkie pola i klikamy przycisk **Instaluj**.
6. Przechodzimy na stronę sklepu.

## 3. Instalacja / Wgrywanie - Serwer
1. Wypakowujemy archiwum **zip** i wgrywamy wszystkie pliki na FTP naszego serwera.
2. Następnie postępujemy według poniższych instrukcji, zależnie od tego na jaki serwer wgrywamy sklep
    1. [AMX Mod X](https://github.com/gammerce/plugin-amxmodx/wiki/Konfiguracja-pluginu)
    2. [SOURCEMOD](https://github.com/gammerce/plugin-sourcemod/wiki/Konfiguracja-pluginu)

## 4. Konfiguracja
1. Włączamy stronę z naszym nowozainstalowanym sklepem, logujemy się wpisując dane podane podczas instalacji. Po prawej stronie klikamy **Panel Admina**. Po załadowaniu się strony logujemy się ponownie. Po zalogowaniu klikamy po lewej stronie zakładkę **Ustawienia Sklepu**.
2. Obowiązkowo wypełniamy poniższe pola. Bez tego sklep nie będzie działał prawidłowo !!
    1. Adres sklepu
    2. Domyślna platforma płatności SMS
3. Przy tworzeniu nowej platformy płatności przydatne może okazać zapoznanie z: [Jak znaleźć API w konkretnych serwisach](https://github.com/gammerce/sklep-sms/wiki/FAQ#jak-znale%C5%BA%C4%87-api-w-konkretnych-serwisach) pkt. 7
4. W zakładce **Serwery** dodajemy te serwery na których zostanie uruchiomiony sklep. Dla każdego z nich generujemy token, który następnie podajemy w pliku konfiguracyjnym na serwerze.
5. W zakładce **Cennik** podajemy ceny poszczególnych usług, ich ilość oraz na których serwerach dana cena ma obowiązywać.

## 5. Pozostałe
1. Do prawidłowego funkcjonowania sklep wymaga dodania poniższego zadania/polecenia do cronjob'a
    ```bash
    /usr/bin/wget -O /dev/null http://adres_sklepu.pl/api/cron
    ```
    Zadanie najlepiej ustawić na wykonywanie się co **10 minut**.

2. Przed oddaniem sklepu do użytku warto wyedytować strony **Regulamin** oraz **Kontakt**. W tym celu należy wejść na `PA: Motyw` i wyedytować szablony `shop/pages/contact` oraz `shop/pages/regulations`

## 6. Konfiguracja platform płatności
W celu skonfigurowania modułu płatności należy przejść do zakładki **Platformy płatności** w PA sklepu SMS, a następnie nacisnąć przycisk **Dodaj**. Instrukcje konfiguracji konkretnych API płatności znajdziesz poniżej.
1. [CashBill](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-CashBill)
2. [TPay](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-TPay)
3. [MicroSMS](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-MicroSMS)
4. [SimPay](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-SimPay)
5. [PayPal](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-PayPal)
