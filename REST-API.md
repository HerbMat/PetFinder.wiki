Tutaj znajdziesz opis usług REST API udostępnianych przez aplikację. Wszystkie usługi przyjmują oraz zwracają wiadomości w formacie JSON, w związku z czym każde zapytanie powinno być opatrzone nagłówkami:
- `Content-Type: application/json`
- `Accept: application/json`

Usługi można testować korzystając z `curl`. Przykładowe zapytanie tworzące użytkownika:

```bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST --data 'login=uzytkownik&email=uzytkownik@email.com&password=mojehaslo&repeatPassword=mojehaslo' http://localhost:8080/api/user/register
```

# Użytkownicy

## Rejestracja
### `POST` `/api/user/register`

#### Parametry zapytania
| Parametr         | Opis                          |
|------------------|-------------------------------|
| `login`          | Login użytkownika             |
| `email`          | Adres email użytkownika       |
| `password`       | Hasło użytkownika             |
| `repeatPassword` | Powtórzenie hasła użytkownika |

#### Przykładowe ciało zapytania
```json
{
    "login": "login_uzytkownika",
    "email": "uzytkownik@email.com",
    "password": "mojehaslo",
    "repeatPassword": "mojehaslo"
}
```

#### Odpowiedzi

- **Utworzono użytkownika**

  HTTP `201 Created` 

  ```json
  {
      "message": "",
      "responseCode": 0,
      "status": "registered",
      "responseObject": {
          /* ... */
      }
  }
  ```

- **Nieprawidłowy format adresu email**

  HTTP `400 Bad Request`

  ```json
  {
      "message": "Given email address is invalid.",
      "responseCode": 1,
      "status": "invalid email",
      "responseObject": {
          ...
      }
  }
  ```

- **Podany login istnieje w bazie danych**

  HTTP `400 Bad Request`

  ```json
  {
      "message": "User '...' already exists.",
      "responseCode": 2,
      "status": "login exists",
      "responseObject": {
          ...
      }
  }
  ```

- **Podany email istnieje w bazie danych**

  HTTP `400 Bad Request`

  ```json
  {
      "message": "Email '...' is already used.",
      "responseCode": 3,
      "status": "email exists",
      "responseObject": {
          ...
      }
  }
  ```

- **Hasła nie zgadzają się**

  HTTP `400 Bad Request`

  ```json
  {
      "message": "Passwords does not match.",
      "responseCode": 4,
      "status": "passwords does not match",
      "responseObject": {
          ...
      }
  }
  ```

# Standardowe odpowiedzi
## Ogólny format odpowiedzi
```json
{
    "message": "",            // Długi opis odpowiedzi (najczęściej wiadomość wyjątku)
    "responseCode": 0,        // Kod odpowiedzi (0 dla sukcesu, > 0 dla błędów)
    "status": "some status",  // Krótki opis statusu odpowiedzi
    "requestObject": {        // Obiekt przekazany w zapytaniu
        ...
    }
}
```