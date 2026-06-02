# Sprawozdanie: Lab 13 

## 1. Uruchomienie aplikacji
Aplikację uruchomiono w trybie "detach" poleceniem:
`docker compose up -d`

**Wynik działania:**
nazar@nazar-Aspire-A315-23:~/doker/labka13$ docker compose up -d
[+] up 50/50
 ✔ Image phpmyadmin:5.2      Pulled                                        28.9s
 ✔ Image nginx:1.25-alpine   Pulled                                        18.3s
 ✔ Image php:8.2-fpm-alpine  Pulled                                        20.9s
 ✔ Network labka13_backend   Created                                       0.2s
 ✔ Network labka13_frontend  Created                                       0.1s
 ✔ Volume labka13_mysql_data Created                                       0.0s
 ✔ Container lemp_mysql      Created                                       1.3s
 ✔ Container lemp_php        Created                                       1.2s
 ✔ Container lemp_nginx      Created                                       0.3s
 ✔ Container lemp_phpmyadmin Created                                       0.3s

## 2. Weryfikacja działających kontenerów
Polecenie sprawdzające status usług:
`docker compose ps`

**Wynik działania:**
nazar@nazar-Aspire-A315-23:~/doker/labka13$ docker compose ps
NAME              IMAGE                COMMAND                  SERVICE      CREATED          STATUS          PORTS
lemp_mysql        mysql:8.0            "docker-entrypoint.s…"   mysql        57 seconds ago   Up 54 seconds   3306/tcp, 33060/tcp
lemp_nginx        nginx:1.25-alpine    "/docker-entrypoint.…"   nginx        56 seconds ago   Up 54 seconds   0.0.0.0:4001->80/tcp, [::]:4001->80/tcp
lemp_php          php:8.2-fpm-alpine   "docker-php-entrypoi…"   php          57 seconds ago   Up 55 seconds   9000/tcp
lemp_phpmyadmin   phpmyadmin:5.2       "/docker-entrypoint.…"   phpmyadmin   56 seconds ago   Up 54 seconds   0.0.0.0:6001->80/tcp, [::]:6001->80/tcp

## 3. Dowód działania strony (Nginx + PHP)
Z poziomu przeglądarki wejście na adres `http://localhost:4001` serwuje plik `index.php` zawierający funkcję `phpinfo()`.
Rzut ekranu z wynikiem działania strony dołączony z plikami

## 4. Inicjalizacja testowej bazy danych przez phpMyAdmin
Aby udowodnić możliwość zalogowania i inicjalizacji bazy:
- Zalogowano się pod adresem: `http://localhost:6001`
- Serwer: `mysql`
- Użytkownik: `root`
- Hasło: `rootpassword`

Z poziomu panelu graficznego pomyślnie utworzono nową testową bazę danych.
Rzut ekranu z wynikiem działania phpmyadmin dołączony z plikami

## 5. Zatrzymanie środowiska
Po zakończonej pracy kontenery zatrzymano i usunięto poleceniem:
`docker compose down`