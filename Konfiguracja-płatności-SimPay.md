## Opis pól

**SMS**
* `KEY` - wartość pola `Klucz API` w zakładce `API` w [panelu SimPay](https://simpay.pl/panel/Client/API)
* `SECRET` - wartość pola `Hasło API` w zakładce `API` w [panelu SimPay](https://simpay.pl/panel/Client/API)
* `SMS SERVICE ID` - identyfikator usługi SMS Premium w [panelu SimPay](https://simpay.pl/panel/Services/list_all)
* `KOD SMS` - kod sms, który ustaliliśmy tworząc usługę `SMS Premium`

**Direct Billing**
* `DIRECT BILLING SERVICE ID` - identyfikator usługi Direct Billing w [panelu SimPay](https://simpay.pl/panel/Services_db/list) 
* `DIRECT BILLING API KEY` - klucz API usługi Direct Billing

## Stworzenie usługi direct billing
W panelu SimPay należy podać następujące wartości

| Pole        | Wartość           | Przykładowa wartość  |
| ------------- |-------------| -----|
| URL Przekierowania Po Poprawnej Transakcji | https://{twoj-adres-sklepu.pl}/page/payment_success | `https://sklep.sklep-sms.pl/page/payment_success` |
| URL Przekierowania Po Błędnej Transakcji | https://{twoj-adres-sklepu.pl}/page/payment_error |   `https://sklep.sklep-sms.pl/page/payment_error` |
| Adres API | https://{twoj-adres-sklepu.pl}/api/ipn/direct-billing/{id_platformy_płatnosci} |   `https://sklep.sklep-sms.pl/api/ipn/direct-billing/1` |