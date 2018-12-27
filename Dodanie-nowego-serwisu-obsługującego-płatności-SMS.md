1. Wstawiamy do bazy do tabeli `ss_transaction_services` nowy wiersz. Opis kolumn:
    * `id` - id serwisu obsługującego płatności
    * `name` - nazwa serwisu obsługującego płatności
    * `data` - dodatkowe dane, które użytownik może edytować w panelu admina ( np. API )
    * `data_hidden` - dodatkowe dane, których użytownik nie może edytować w panelu admina
    * `sms` - czy usługa obsługuje płatności SMS
    * `transfer` - czy usługa obsługuje płatności przelewem

2. Wstawiamy do tabeli `ss_sms_numbers` nowe wiersze. Opis kolumn:
    * `number` - numer na który klienci sklepu będą mogli wysyłać SMSy
    * `tariff` - taryfa, którą wart będzie kod zwrotny uzyskany poprzez wysłanie sms na powyższy numer
    * `service` - którego serwisu tyczą się powyższe dwie wartości ( podajemy tu id serwisu, które podaliśmy we wcześniejszym zapytaniu )

3. Tworzymy nowy plik `*.php`, który będzie zawierał klasę, której zadaniem będzie obsługa API serwisu płatności. Nazwa pliku musi być taka sama jak nazwa klasy.
      
    Poniżej przedstawiony jest kod ( wraz z komentarzami ) przykładowego pliku obsługującego API płatności

    ```php
    <?php
    namespace App\Verification;

    use App\Verification\Abstracts\PaymentModule;
    use App\Verification\Abstracts\SupportSms;
    use App\Verification\Exceptions\BadCodeException;
    use App\Verification\Exceptions\InsufficientDataException;
    use App\Verification\Exceptions\NoConnectionException;
    use App\Verification\Exceptions\UnknownErrorException;
    use App\Verification\Exceptions\WrongCredentialsException;
    use App\Verification\Results\SmsSuccessResult;

    class ApiExample extends PaymentModule implements SupportSms
    {
        // Stała, której należy przypisać tę samą wartość,
        // którą podaliśmy jako wartość kolumny id w tabeli ss_transaction_services
        protected $id = "example";

        //
        // Funkcja, której zadaniem jest zweryfikowanie poprawości kodu SMS ( $returnCode ),
        // wysłanego na konkretny numer ( $number )
        //
        // $returnCode - kod do weryfikacji
        // $number - numer na który został wysłany SMS
        // -----------------------------
        // Funkcja powinna zwracać obiekt klasy App\Verification\Results\SmsSuccessResult
        // Może także rzucać wyjątki, które dziedziczą po klasie App\Verification\Exceptions\SmsPaymentException
        //
        public function verifySms($returnCode, $number) {
            // Sam proces weryfikacji kodu zwrotnego jest inny dla każdego serwisu.
            // Jego dokładna dokumentacja powinna znajdować się na stronie serwisu.
            $status = file_get_contents("http://adres_weryfikatora_api.pl/skrypt.php?kod=".urlencode($sms_code)."&sms=".urlencode($sms_number)."&email=".urlencode($this->data['email']));

            if( $status == "0" ) {
                throw new BadCodeException();
            }

            if( $status == "1" ) {
                return new SmsSuccessResult();
            }

            if( $status == "2" ) {
                throw new WrongCredentialsException();
            }

            if( $status == "3" ) {
                throw new InsufficientDataException();
            }

            throw new UnknownErrorException();
        }

        //
        // Funkcja, ktora ma zwracac tresc, ktora uzytkownik ma wpisac
        // podczas wysylania smsa
        //
        public function getSmsCode()
        {
            return $this->data['sms_text'];
        }
    }

    ?>
    ```

5. Plik `ApiExample.php` wrzucamy do folderu `includes/Verification`