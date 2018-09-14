***
**Poradnik został napisany bardzo powierzchownie. Aby w pełni nauczyć się tworzenia modułów usług, musisz zaznajomić się z kodem już stworzonych modułów.**
***

Moduł usługi to zestaw metod umożliwiających stworzenie nowej usługi, a następnie obsługiwanie jej. Zadaniem modułu usługi jest między innymi:

* Obsługa zakupu usługi
* Obsługa tworzenia nowej usługi ( PA )
* Obsługa edycji / dodawania użytkownikom nowych usług ( PA )
* itd.

## Przygotowanie

### Co MUSISZ umieć, aby stworzyć moduł usługi:

* Programowanie obiektowe w PHP
* HTML
* Podstawy JavaScriptu oraz jQuery
* Tworzenie zapytań do bazy MySQL
* Umiejętność analizy kodu obecnie już stworzonych modułów

### Podstawowa nomenklatura:

* PA - panel admina
* Silnik - rdzeń sklepu SMS który wszystkim zarządza
* Moduł usługi - zestaw metod obsługujących funkcjonowanie usługi np. Extra flags, MyBB extra groups
* Usługa - coś nabywalnego, co tworzymy w PA w zakładce Usługi np. VIP, Rezerwacja slota
* Usługa gracza - usługa nabyta przez gracza
* Moduł - alias słowa moduł usługi
* Klasa modułu - klasa modułu (nie simple!)


## Podstawowe informacje o funkcjonowaniu modułów usług w sklepie SMS

* Wszystkie moduły znajduja się w lokalizacji: `includes/services/`
* Każdy moduł jest klasą, która rozszerza (dziedziczy) po klasie `Service`. Dodatkowo moduły usług mogą implementować interfejsy, gdzie każdy interfejs to jakaś funkcjonalość. Jeżeli zaimplementujemy interfejs np. `IService_Purchase`, to w ten sposób dajemy znać silnikowi sklepu, że nasz moduł jest w stanie obsługiwać zakupy.
* Wszystkie moduły składają się z **dwóch klas**: Simple i zwykłej. W klasie Simple implementujemy te metody i definiujemy te właściwości, które są potrzebne nawet wtedy, gdy moduł nie wie jeszcze jaką usługę obsługuje (np. dodanie nowej usługi w PA).
    W skrócie: **Moduł usługi** extends **Moduł usługi simple** extends **Service**


## Zaczynamy kodzić!

1. Tworzymy plik `id_modulu.php` i wrzucamy go do lokalizacji: `includes/services/`. Jego szkielet powinien wyglądać następująco:
    ```php
    <?php

    $heart->register_service_module("example", "Przykład", "ServiceExample", "ServiceExampleSimple");

    class ServiceExampleSimple extends Service
    {
        const MODULE_ID = "example";
    }

    class ServiceExample extends ServiceExampleSimple
    {
    }
    ```

    1. W linii 3-ciej informujemy silnik, że nasz moduł istnieje.
        * 1 argument - id modułu (każdy moduł musi mieć unikalny identyfikator)
        * 2 argument - nazwa modułu przyjazna oczom
        * 3 argument - nazwa klasy modułu
        * 4 argument - nazwa klasy simple modułu
    2. W linii 7-mej podajemy takie samo ID jak w 1 argumencie metody `register_service_module`.
    3. W tym momencie możemy już utworzyć nową usługę, którą będzie obsługiwał nasz moduł (PA -> Usługi -> Dodaj usługę)

2. Moduł możemy teraz rozszerzać o dodatkowe funkcjonalności (które będziemy musieli zakodzić). Lista interfejsów, które moduł może implementować znajduje się w lokalizacji: `includes/services/interfaces/`.

3. Przykładowy moduł implementujący interfejsy `IService_Purchase` oraz `IService_PurchaseOutside`
    ```php
    <?php

    $heart->register_service_module("example", "Inne", "ServiceExample", "ServiceExampleSimple");

    class ServiceExampleSimple extends Service implements IService_Create, IService_AdminManage
    {
        const MODULE_ID = "example";
    }

    class ServiceExample extends ServiceExampleSimple implements IService_Purchase, IService_PurchaseOutside
    {
        /**
         * Metoda która sprawdza poprawność wprowadzonych danych zakupu,
         * wywoływana gdy zakup został przeprowadzony z zewnątrz, nie przez formularz na stronie WWW.
         *
         * @param Entity_Purchase $purchase_data
         *
         * @return array
         *  status => string id wiadomości,
         *  text => string treść wiadomości
         *  positive => bool czy udało się przeprowadzić zakup czy nie
         *  [data => array('warnings' => array())]
         *  [purchase_data => Entity_Purchase dane zakupu]
         */
        public function purchase_data_validate($purchase_data)
        {
            global $heart, $db, $lang;

            $warnings = array();

            // Serwer
            $server = array();
            if (!strlen($purchase_data->getOrder('server'))) {
                $warnings['server'][] = $lang->must_choose_server;
            }
            else {
                // Sprawdzanie czy serwer o danym id istnieje w bazie
                $server = $heart->get_server($purchase_data->getOrder('server'));

                // Danej usługi nie można zakupić na danym serwerze
                if (!$heart->server_service_linked($server['id'], $this->service['id']))
                    $warnings['server'][] = $lang->chosen_incorrect_server;
            }

            // E-mail
            if (strlen($purchase_data->getEmail()) && $warning = check_for_warnings("email", $purchase_data->getEmail())) {
                $warnings['email'] = array_merge((array)$warnings['email'], $warning);
            }

            // Jeżeli są jakieś błedy, to je zwróć
            if (!empty($warnings)) {
                return array(
                    'status' => "warnings",
                    'text' => $lang->form_wrong_filled,
                    'positive' => false,
                    'data' => array('warnings' => $warnings)
                );
            }

            $purchase_data->setOrder(array(
                'amount' => $price['amount']
            ));

            $purchase_data->setPayment(array(
                'cost' => $heart->get_tariff_provision($purchase_data->getTariff())
            ));

            return array(
                'status' => "ok",
                'text' => $lang->purchase_form_validated,
                'positive' => true,
                'purchase_data' => $purchase_data
            );
        }

        /**
         * Metoda wywoływana, gdy usługa została prawidłowo zakupiona
         *
         * @param Entity_Purchase $purchase_data
         * @return integer        value returned by function add_bought_service_info
         */
        public function purchase($purchase_data)
        {
            return add_bought_service_info(
                $purchase_data->user->getUid(), $purchase_data->user->getUsername(), $purchase_data->user->getLastip(), $purchase_data->getPayment('method'),
                $purchase_data->getPayment('payment_id'), $this->service['id'], $purchase_data->getOrder('server'), $purchase_data->getOrder('amount'),
                $purchase_data->getOrder('auth_data'), $purchase_data->getEmail()
            );
        }
    }
    ```

4. Każdy moduł może przechowywać dodatkowe pliki (js, html, css) w odpowiednich folderach:
    * includes/languages/id\_jezyka/id\_modulu.php - biblioteka językowa ładowana zawsze
    * jscripts\[/admin\]/pages/id\_modulu.js - plik \*.js ładowany tylko na konkertnej stronie
    * jscripts/services/id\_modulu.js - plik \*.js ładowany zawsze
    * styles\[/admin\]/pages/id\_modulu.css - plik \*.css ładowany tylko na konkertnej stronie
    * styles/services/id\_modulu.css - plik \*.css ładowany zawsze
    * themes/id\_motywu/services/id\_modulu/\* - tutaj powinny się znajdować wszystkie szablony \*.html z których korzysta moduł