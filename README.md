# mailer

Biblioteka w języku [Sowa](https://github.com/sowalang/sowa): e-maile z załącznikami przez serwer SMTP, np. faktura w PDF. Cała rozmowa z serwerem, razem z logowaniem, jest napisana w Sowie. Szyfruje ją system.

**Wersje 0.x są próbne.** Funkcje i typy mogą się zmienić w każdej wersji.

```sh
sowa add https://github.com/sowalang/mailer
```

Potrzebna jest Sowa z wbudowanym typem `File`. Wersja 0.3.1 jeszcze go nie ma.

## Jak użyć

`sowa add` dopisuje bibliotekę do `sowa.toml`. Serwer i nadawcę dopisuje się samemu:

```toml
[resources]
mail = { type = "Tcp", url = "smtp://smtp.firma.pl:587?from=faktury@firma.pl", login_env = "SMTP_LOGIN", only = ["mailer"] }
```

`SMTP_LOGIN` to zmienna środowiskowa z tekstem `użytkownik:hasło`. Nadawcą jest zawsze adres z `from`, więc widać go w `sowa.toml`, a kod go nie zmieni.

```
fn send_invoice(to: mailer.Address, pdf: Bytes, mail: Tcp) -> mailer.Delivery | mailer.Refused | TcpError
  letter = mailer.message(to, "Faktura 1/2027", html"<p>Dzień dobry, faktura jest w załączniku.</p>")
  return mailer.send(letter with attachments: [File(name: "faktura.pdf", content: pdf)], mail)
```

Pozostałe pola ustawia się tak samo, przez `with`:

| Chcę | Pole |
|---|---|
| wysłać do kilku osób | `to` |
| wysłać kopię albo ukrytą kopię | `copy`, `hidden_copy` |
| dostać odpowiedź na inny adres | `reply_to` |
| pokazać nazwę firmy przed adresem nadawcy | `from_name` |
| dodać pliki | `attachments` |

Typy i funkcje opisuje [src/mailer.sowa](src/mailer.sowa).

## Co znaczy wynik

| Wynik | Co się stało | Co zrobić |
|---|---|---|
| `Accepted` | Serwer przyjął wiadomość i dostarczy ją później. | nic |
| `Refused` z kodem 400–499 | Wiadomość nie wyszła do nikogo, ale przeszkoda jest chwilowa. | spróbować później |
| `Refused` z kodem 500–599 | Wiadomość nie wyszła do nikogo, np. nie ma takiej skrzynki. | poprawić adres, treść albo ustawienia |
| `TcpError` | Zerwało się połączenie albo nie udało się go otworzyć. Powód jest w logu. | sprawdzić, czy wiadomość doszła, bo serwer mógł ją już przyjąć |

Gdy serwer odmówi choć jednemu odbiorcy, wiadomość nie wychodzi do nikogo, a `message` zaczyna się od jego adresu. `Accepted` nie znaczy, że wiadomość jest w skrzynce. O późniejszym zwrocie serwer pisze na adres nadawcy.

## Testy bez serwera

`sowa test` nie wysyła poczty. Za serwer odpowiada atrapa:

```toml
[resources.test]
mail = { type = "Tcp", url = "smtp://localhost:25?from=faktury@firma.pl", fake = "test_mail" }
```

Stoi w `tests/`, bo to kod tylko do testów:

```
// tests/fakes.test.sowa
fn test_mail(sent: Bytes) -> Bytes
  return mailer.fake(sent, ["nieznany@example.com"])
```

Przyjmuje wszystko poza wiadomościami do adresów z listy. Dla nich `send` daje `Refused`.

## Bezpieczeństwo

- **Szyfrowanie (TLS) jest obowiązkowe**, poza serwerem na tym samym komputerze. Port 465 i `smtps://` szyfrują od pierwszego bajtu, a pozostałe przez STARTTLS. Bez szyfrowania biblioteka nie wyśle ani hasła, ani wiadomości.
- **Certyfikat** musi pasować do nazwy serwera. Gdy podpisał go własny urząd, jego plik podaje `ca` w `sowa.toml`.
- **Temat, nazwa nadawcy i nazwa pliku** mogą pochodzić od obcej osoby. Nie dodadzą nagłówka ani odbiorcy.
- **Nazwa pliku** traci znaki, które ukrywają prawdziwe rozszerzenie.
- **Wartości w treści** wstawione w `html"…"` Sowa zabezpiecza sama.
- **Inne ustawienie w adresie serwera** to błąd przy wysyłaniu, a nie coś, co biblioteka pominie.

## Co warto wiedzieć

- **Połączenie** zostaje otwarte dla następnych wiadomości. Gdy serwer je zamknie, następna wiadomość otworzy nowe.
- **Duże pliki.** Plik w liście zajmuje o jedną trzecią więcej miejsca. Gdy serwer podaje swój limit, odmowa przychodzi przed wysłaniem całości.
- **Data.** Biblioteka nie dodaje nagłówka `Date`, bo zegar Sowy nie zna strefy czasowej. Zwykle dopisuje go serwer, który wysyła pocztę.
- **W `db.transaction`** nie da się wysłać wiadomości. Najpierw zapisz dane, potem wyślij.

## Czego nie ma

Wersji tekstowej obok HTML, obrazków wstawionych w treść, adresów z polskimi znakami, podpisu DKIM (zwykle dodaje go serwer) i logowania OAuth, którego wymagają niektóre serwery, np. Microsoft 365.

## Zmiany w bibliotece

```sh
sowa check
sowa test
sowa review --base main
```

Wynik tych poleceń wklej do opisu PR. Resztę opisu, czyli co ma przejrzeć człowiek, tłumaczy [Opis PR w Sowie](https://github.com/sowalang/sowa/blob/main/docs/pull-requests.md).

Wersja to tag `vX.Y.Z`. Wydanego tagu się nie przesuwa: programy mają w `sowa.toml` hash plików i odrzucą inną treść. Poprawka to zawsze nowa wersja.

## Licencja

[MIT](LICENSE)
