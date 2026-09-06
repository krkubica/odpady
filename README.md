# Odpady Skierniewice

PWA pod adresem https://krkubica.github.io/odpady/ z wyborem adresu w Skierniewicach i powiadomieniami push dzień przed odbiorem.

Dane obejmują 294 pozycje adresowe nieruchomości zamieszkałych, przypisane do 24 oficjalnych kalendarzy EKO-REGION na 2026 rok. Wybór jest zapisywany na telefonie i w dokumencie urządzenia w Firebase. Harmonogram wysyłki pobiera przypisany kalendarz dla każdego telefonu. Starsze rejestracje bez przypisania zachowują kalendarz nr 15 dla Zagajnikowej.

## Utrzymanie

- Publiczne pliki statyczne: repozytorium `krkubica/odpady`.
- Prywatna wysyłka: repozytorium `krkubica/odpady-zagajnikowa`.
- Firebase: projekt `odpady-zagajnikowa`; reguły dopuszczają zapis ulicy i identyfikatora jednego z 24 kalendarzy.
- Sekret GitHub Actions `FIREBASE_SERVICE_ACCOUNT` pozostaje bez zmian i nie występuje w plikach.
- Harmonogram obowiązuje wyłącznie w 2026 roku. Po publikacji nowych kalendarzy na 2027 trzeba wymienić dane w stronie i schedulerze.

Źródło danych: https://eko-region.pl/miasto/miasto-skierniewice/ — stan sprawdzony 6 września 2026.
