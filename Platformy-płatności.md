Wraz z wersją sklepu [__3.10.0__](https://github.com/gammerce/sklep-sms/releases/tag/3.10.0) pojawiła się funkcjonalność **Platformy płatności**, która zastępuje Metody płatności.

### Co nowego
Od teraz każdy serwer może korzystać z innej konfiguracji tego samego API płatności. Wystarczy utworzyć kilka platform płatności z różną konfiguracją. Następnie w ustawieniach serwera wybrać odpowiednią platformę.

Metody płatności powinny zostać automatycznie zmigrowane na platformy płatności. W przypadku napotkania problemu należy utworzyć issue z odpowiednim jego opisem: https://github.com/gammerce/sklep-sms/issues

### Zmiany
Jeżeli korzystasz z płatności internetowych dostarczanych przez **CashBill**, będziesz musieć zmienić wartość pola `Adres serwerowego potwierdzenia transakcji`. Więcej informacji: [Konfiguracja płatności CashBill](https://github.com/gammerce/sklep-sms/wiki/Konfiguracja-p%C5%82atno%C5%9Bci-CashBill)