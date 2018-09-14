.code\_box { overflow: auto; background: rgb(244, 250, 255); padding: 6px; border: 1px solid #000; }

### Dodawanie nowego serwisu obsługującego płatności SMS

1.  Wstawiamy do bazy do tabeli **ss\_transaction\_services** nowy wiersz. Opis kolumn:
    *   id - id serwisu obsługującego płatności
    *   name - nazwa serwisu obsługującego płatności
    *   data - dodatkowe dane, które użytownik może edytować w panelu admina _( np. API )_
    *   data\_hidden - dodatkowe dane, których użytownik nie może edytować w panelu admina
    *   sms - czy usługa obsługuje płatności SMS
    *   transfer - czy usługa obsługuje płatności przelewem
2.  Wstawiamy do tabeli **ss\_sms\_numbers** nowe wiersze. Opis kolumn:
    *   number - numer na który klienci sklepu będą mogli wysyłać SMSy
    *   tariff - taryfa, którą wart będzie kod zwrotny uzyskany poprzez wysłanie sms na powyższy numer
    *   service - którego serwisu tyczą się powyższe dwie wartości _( podajemy tu id serwisu, które podaliśmy we wcześniejszym zapytaniu )_
3.  Tworzymy nowy plik \*.php, który będzie zawierał klasę, której zadaniem będzie obsługa API serwisu płatności. Nazwa pliku jest dowolna.  
      
    Poniżej przedstawiony jest kod _( wraz z komentarzami )_ przykładowego pliku obsługującego API płatności
    
4.  Metoda verify\_sms powinna zwrócić tablicę, której index **status** ma przyjąć jedną z poniższych wartości:
    *   OK - gdy wszystko przebiegło bezproblemowo, kod sms został zweryfikowany prawidłowo.
    *   BAD\_CODE - błędny kod zwrotny.
    *   SERVER\_ERROR - błąd serwisu obsługującego płatności.
    *   BAD\_API - gdy podane API/ID konta przez użytkownika jest błędne.
    *   NO\_CONNECTION - brak połączenia z serwisem obsługującym płatności.
    *   ERROR - nieznany błąd.
5.  Plik php wrzucamy do folderu _includes/verification_