# MCP-Cezar — odczyt danych Allegro dla MARKA

MCP-Cezar to wewnętrzna integracja firmy MARKA z jej kontem sprzedawcy na Allegro. Na polecenie operatora Cezar korzysta z oryginalnego Allegro Open MCP, aby odczytywać dane potrzebne do analizy sprzedaży i opłat.

## Uprawnienia Allegro

- `allegro:api:sale:offers:read` — dane ofert
- `allegro:api:orders:read` — dane zamówień
- `allegro:api:billing:read` — opłaty i saldo
- `allegro:api:payments:read` — dane płatności
- `allegro:api:shipments:read` — dane przesyłek
- `allegro:api:affiliate:read` — dane Allegro Affiliate Business

Właściciel zatwierdza zakresy przez OAuth Device flow i zarządza powiązaniem w ustawieniach konta Allegro. Dostęp do danych przez API określają przyznane zakresy odczytu. Poświadczenia przechowuje operator w odseparowanym środowisku lokalnym. Wyniki analiz ograniczają dane kupujących do informacji potrzebnych do danego zadania.

Zweryfikowaliśmy połączenie w Sandboxie i na produkcji, w tym odnowienie produkcyjnej autoryzacji oraz odczyt po odnowieniu. Statystyki kampanii Cezar uzupełnia z eksportów Allegro Ads udostępnionych przez operatora.

**Kontakt w sprawie integracji** — [info@sklepmarka.pl](mailto:info@sklepmarka.pl)
