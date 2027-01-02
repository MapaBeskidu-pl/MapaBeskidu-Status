# MapaBe Status & Health Monitor 🟢

Publiczne repozytorium statusu projektu **[MapaBeskidu.pl](https://mapabeskidu.pl)**.
Ten kod operuje całkowicie poza serwerem OVH i ma za zadanie z zewnątrz monitorować stan strony internetowej, wydajność (Lighthouse) oraz wczesne wykrywanie awarii.

### Bieżący stan:
* **Uptime (Dostępność):** [![Uptime Monitor](https://github.com/MapaBeskidu-pl/MapaBeskidu-Status/actions/workflows/uptime.yml/badge.svg)](https://github.com/MapaBeskidu-pl/MapaBeskidu-Status/actions/workflows/uptime.yml)
* **Lighthouse (Wydajność):** [![Lighthouse CI](https://github.com/MapaBeskidu-pl/MapaBeskidu-Status/actions/workflows/lighthouse.yml/badge.svg)](https://github.com/MapaBeskidu-pl/MapaBeskidu-Status/actions/workflows/lighthouse.yml)

## Jak to działa?
1. **Uptime Monitor**: GitHub Actions wysyła zapytania GET pod trzy adresy i dopisuje wyniki do `history.json`. Plakietka u góry zmienia się na czerwoną tylko wtedy, gdy błąd zwróci strona główna.

   | Identyfikator | Adres | Co sprawdza |
   | --- | --- | --- |
   | `frontend` | `https://mapabeskidu.pl` | strona główna |
   | `hazards-api` | `https://soszajfpzjjpfhymousc.supabase.co/functions/v1/hazards/state` | API zagrożeń na szlakach, z którego korzysta mapa |
   | `imgw-warnings` | `https://danepubliczne.imgw.pl/api/data/warningsmeteo` | ostrzeżenia meteorologiczne IMGW-PIB, z których korzysta mapa |
2. **Lighthouse CI**: Raz dziennie (harmonogram na 3:00 UTC, start bywa opóźniony o kilka godzin) Lighthouse otwiera stronę w symulowanym telefonie i mierzy prędkość ładowania oraz podstawy SEO. Wyniki są dostępne w zakładce **Actions**.

## Jak często?
Harmonogram w `uptime.yml` przewiduje test co 15 minut. GitHub opóźnia i pomija zadania z harmonogramu, gdy ma duże obciążenie ([dokumentacja](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)). Od 2.09.2026 do 2.01.2027 zapisało się 549 testów: mediana odstępu to 4,8 godziny, najkrótszy odstęp 1,6 godziny, najdłuższy 26,4 godziny. Krótsza awaria może więc nie trafić do historii.

## Wycofane sondy
Wpisy `backend` i `imgw` w `history.json` pochodzą z sond pod nieaktualnymi adresami. Zostają jako zapis i nie liczą się do dostępności nowych sond.

- `backend` pytał o `https://mapabeskidu.pl/api/get-alerts.php`. Adres odpowiadał 200 do 7.09.2026, potem głównie 404, bo plik usunięto z serwisu.
- `imgw` pytał o `https://meteo.imgw.pl/api/meteo/messages/2/osmet/latest/json`. Adres ani razu nie odpowiedział 200.
