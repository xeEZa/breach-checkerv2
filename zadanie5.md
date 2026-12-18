zad1
 ✔ Image breach-checker-backend        Built                                                                                                                                                                         2.0s
 ✔ Image breach-checker-frontend       Built                                                                                                                                                                         2.0s
 ✔ Network breach-checker_default      Created                                                                                                                                                                       0.0s
 ✔ Container breach-checker-db-1       Healthy                                                                                                                                                                       6.0s
 ✔ Container breach-checker-backend-1  Healthy                                                                                                                                                                      11.6s
 ✔ Container breach-checker-frontend-1 Started  

zad2
INSERT 0 1
 {"found":true}
 
 down + up
 {"found":true}

 down -v + up

 {"found":false}

 zad3

 NAME                        IMAGE                     COMMAND                  SERVICE    CREATED              STATUS                        PORTS
breach-checker-backend-1    breach-checker-backend    "python app.py"          backend    About a minute ago   Up About a minute (healthy)   5000/tcp
breach-checker-backend-2    breach-checker-backend    "python app.py"          backend    About a minute ago   Up About a minute (healthy)   5000/tcp
breach-checker-backend-3    breach-checker-backend    "python app.py"          backend    About a minute ago   Up About a minute (healthy)   5000/tcp
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         About a minute ago   Up About a minute (healthy)   5432/tcp
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   About a minute ago   Up 19 seconds                 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

docker compose exec frontend nslookup backend
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:

Non-authoritative answer:
Name:   backend
Address: 172.19.0.5
Name:   backend
Address: 172.19.0.3
Name:   backend
Address: 172.19.0.4

ruch trafiał do jednej repliki bo frontend najpierw widział jeden backend bo nginx w momencie startu rozwiazuje tylko raz nazwe backend, po restarcie nginx został zmuszony do odpytania DNS jeszcze raz, przez co dostał pełną liste adresów IP.