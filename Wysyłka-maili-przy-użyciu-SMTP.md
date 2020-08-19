Wraz z wersją sklepu [__3.15.0__](https://github.com/gammerce/sklep-sms/releases/tag/3.15.0) pojawiła się możliwość skonfigurowania wysyłki maili przy użyciu protokołu SMTP

## Jak skonfigurować SMTP
1. Upewnij się, że sklep jest prawidłowo zainstalowany/zaktualizowany
2. W pliku `confidential/.env` ustaw odpowiednie wartości poniższym zmiennym:
```bash
MAIL_HOST=
MAIL_USERNAME=
MAIL_PASSWORD=
```

Przykładowa konfiguracja pliku `confidential/.env`
```bash
DB_HOST=localhost
DB_DATABASE=sklep_sms
DB_USERNAME=sklep_sms
DB_PASSWORD=secret

MAIL_HOST=smtp.gmail.com
MAIL_USERNAME=example@gmail.com
MAIL_PASSWORD=secret
```
3. Adres email nadawcy należy podać w ustawieniach sklepu w polu `E-mail dla automatu`