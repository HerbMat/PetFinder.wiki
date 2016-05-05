# REST API

Tutaj znajdziesz opis usług REST API udostępnianych przez aplikację. Wszystkie usługi przyjmują oraz zwracają wiadomości w formacie JSON, w związku z czym każde zapytanie powinno być opatrzone nagłówkami:
- `Content-Type: application/json`
- `Accept: application/json`

Usługi można testować korzystając z `curl`. Przykładowe zapytanie tworzące użytkownika:

```bash
curl -H 'Content-Type: application/json' -H 'Accept: application/json' -X POST --data 'login=uzytkownik&email=uzytkownik@email.com&password=mojehaslo&repeatPassword=mojehaslo http://localhost:8080/api/user/register
```

## Użytkownicy

### Rejestracja
#### `POST` `/api/user/register`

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
##### Sukces
- **Utworzono użytkownika**

  HTTP `201 Created` `{"status": "registered"}`

##### Porażka
- **Nieprawidłowy format adresu email**

  HTTP `400 Bad Request` `{"status": "invalid email"}`

- **Podany login istnieje w bazie danych**

  HTTP `400 Bad Request` `{"status": "login exists"}`

- **Podany email istnieje w bazie danych**

  HTTP `400 Bad Request` `{"status": "email exists"}`

- **Hasła nie zgadzają się**

  HTTP `400 Bad Request` `{"status": "passwords does not match"}`