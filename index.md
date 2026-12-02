# MCP-Cezar — raport opłat Allegro dla MARKA

MCP-Cezar to wewnętrzna aplikacja firmy MARKA do analizy kosztów sprzedaży na własnym koncie Allegro. Na żądanie operatora przygotowuje raport opłat i korekt według rynku, waluty i rodzaju opłaty.

Aplikacja korzysta z `GET /billing/billing-entries` i uprawnienia `allegro:api:billing:read`. Właściciel konta samodzielnie zatwierdza dostęp w Allegro przez OAuth Device flow i może go cofnąć w ustawieniach konta.

Połączenie sprawdzono w Allegro Sandbox. W konfiguracji produkcyjnej dostęp do tokenu będzie ograniczony do procesu raportującego i uprawnionego operatora. Cezar otrzyma wyłącznie dane potrzebne do raportu. Przy niepełnym odczycie raport wskaże problem i pominie sumy.

**Kontakt w sprawie integracji** — [info@sklepmarka.pl](mailto:info@sklepmarka.pl)
