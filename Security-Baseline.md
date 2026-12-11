# Security Baseline: Mundiveo infrastructuur

<!-- Dit document volgt de 9 onderdelen uit training 3.2 "Security Baseline, Auditing & Securityadvies".
Alles met _cursief_ moet je nog invullen of controleren. Opmerkingen zoals deze zie je niet op GitHub. -->

## 1. Voorblad en versiebeheer

| | |
|---|---|
| Project | Mundiveo infrastructuur (testomgeving met Docker Compose) |
| Opdrachtgever | Mundiveo (contactpersoon _invullen_) |
| Auteur(s) | Job Petersen (IT, infrastructuur), Jan _achternaam_ en Luuk _achternaam_ (developers) |
| Opleiding | MBO ICT, Gilde Opleidingen |
| Werkproces | P2-K2-W1 (T1 en T2) |
| Datum | 8 december 2026 |
| Versie | 0.1 |

**Wijzigingshistorie**

| Versie | Datum | Wie | Wijziging |
|---|---|---|---|
| 0.1 | 8-12-2026 | Job Petersen | Eerste opzet: scope, inventarisatie, IST, SOLL en testscenario's |
| 0.1 | 9-12-2026 | Job Petersen | Verbetering SEC-GIT-01: ruleset `main beschermen` op `main` (pull request met 1 goedkeuring, bypass-lijst leeg). De IST in hoofdstuk 5 blijft de nulmeting van vóór deze verbetering. |
| 0.1 | 10-12-2026 | Job Petersen | Kubernetes (k3s) vervangen door Docker Compose. Kubernetes is voor onze groep niet verplicht (afgestemd met de docent). SEC-K8S-01 vervangen door SEC-DCK-01. |
| 0.2 | _na 22-1-2027_ | | Auditresultaten van de testdagen verwerkt |
| 1.0 | _na afloop_ | | GAP-analyse, risico's en verbetervoorstellen |

## 2. Doel en scope

**Doel**
Ik leg vast hoe de Mundiveo-testomgeving nu beveiligd is (IST) en hoe die beveiligd moet zijn (SOLL). Op de testdagen controleert een andere groep of de omgeving aan de eisen voldoet.

**Onderzoeksvraag**
In hoeverre voldoet de Mundiveo-testomgeving aan de beveiligingseisen in dit document?

**Binnen scope**
- C01 t/m C07 uit hoofdstuk 3.

**Buiten scope**
- De Proxmox-host zelf en de Proxmox-webinterface.
- De andere VM's op de Proxmox-server (ID 100, 101 en 102).
- Het beheer van de FortiGate. De eigenaar laat alleen de regels zien die over deze VM gaan.
- Het labnetwerk op school (10.10.10.0/24) en alle andere apparaten daarin, ook de VM's van andere projecten.
- Het GitHub-platform zelf. Alleen de instellingen van onze repo vallen binnen scope.

**Toestemming en spelregels**
- De eigenaar (Job Petersen) geeft toestemming om C01 t/m C07 te testen op de testdagen van 15 en 22 januari 2027.
- Geen verstorende tests, zoals DoS- of stresstests.
- Niets aan de omgeving veranderen zonder toestemming van de eigenaar.
- Een wachtwoordtest mag alleen op een testaccount en met maximaal 4 threads.
- Er staan alleen testgegevens in de omgeving.

**Nog af te spreken**
- _Hoe krijgt de testende groep toegang? Een port forward mag niet (eis 10). Opties: testen op locatie in hetzelfde netwerk, of een tijdelijke VPN met een eigen account._
- _Welke testen voert de eigenaar uit terwijl de testende groep meekijkt? (zie kolom "Uitvoering" in 6.1)_

## 3. Inventarisatie

| ID | Component | Functie | Omgeving | Eigenaar | Status | Bestaande maatregelen |
|---|---|---|---|---|---|---|
| C01 | VM `mundiveo-k3s` (Ubuntu 26.04.1 LTS) | Host voor Docker | Proxmox VM 103, IP 10.10.10.51 | Job | Draait | Updates geïnstalleerd, SSH aan, snapshot `mundiveo-1` |
| C02 | Netwerktoegang naar C01 | Scheiding tussen VM en internet | Labnetwerk op school 10.10.10.0/24 achter FortiGate | Job | Draait | Proxmox-firewallvinkje op de netwerkkaart aan |
| C03 | Docker Compose met reverse proxy (Traefik) | Start en verbindt alle containers, regelt HTTPS | Op C01 | Job | Gepland | _nog geen_ |
| C04 | Containers: front-end, API, FFmpeg-worker | De applicatie zelf | Containers in Docker Compose | Jan en Luuk | Gepland | _nog geen_ |
| C05 | MariaDB | Database voor de API | Container op C01 | Job | Gepland | _nog geen_ |
| C06 | MinIO | Objectopslag voor video's | Container op C01 | Job | Gepland | _nog geen_ |
| C07 | GitHub-repository | Code, Docker-bestanden en documentatie | GitHub `jobpetersen/mundiveo-infrastructuur` (public) | Job, Jan en Luuk | Bestaat | Geen bescherming op `main` |

## 4. Normenkader

| Bron | Versie | Waarvoor | Gebruikt bij |
|---|---|---|---|
| CIS Ubuntu Linux 26.04 LTS Benchmark | v1.0.0, Level 1 Server | Linux-instellingen | C01 |
| CIS Docker Benchmark | v1.8.0 (sectie 2: daemon, sectie 4: images en build files) | Docker en Dockerfiles | C03, C04 |
| OWASP ASVS | 5.0.0 (V12 Secure Communication, V16 Logging and Error Handling) | Webapplicatie en API | C03, C04 |
| Documentatie van MariaDB en MinIO | _versie invullen_ | Accounts en rechten | C05, C06 |
| Technische eisen van de opdrachtgever | eis 1 t/m 14 | Afspraken met de klant | Alle |

De eis-ID's (SEC-...) kies ik zelf. Het zijn geen officiële CIS- of OWASP-nummers. De officiële referentie staat in de kolom "Bron". _Exacte controlenummers opzoeken in de PDF's (gratis te downloaden bij CIS na registratie) en invullen waar nu "nr" staat._

## 5. Security Baseline

Status voor de testdagen: alles is **Nog niet getest**. Een ingestelde maatregel is nog geen bewijs dat hij werkt.

| Eis-ID | Comp. | IST | SOLL (toetsbare eis) | Bron | Status |
|---|---|---|---|---|---|
| SEC-LNX-01 | C01 | `PermitRootLogin prohibit-password`: root kan niet met een wachtwoord inloggen, wel met een sleutel. (bron: `sshd -T`, 8-12-2026) | Root kan niet via SSH inloggen (`PermitRootLogin no`). | CIS Ubuntu 26.04 v1.0.0, SSH Server, _nr_ | Nog niet getest |
| SEC-LNX-02 | C01 | `PasswordAuthentication yes`: inloggen met een wachtwoord via SSH staat aan. Gekozen in de installer. (bron: `sshd -T`, 8-12-2026) | Inloggen via SSH kan alleen met een sleutel (`PasswordAuthentication no`). | CIS Ubuntu 26.04 v1.0.0, SSH Server, _nr_ | Nog niet getest |
| SEC-LNX-03 | C01 | UFW staat uit (`Status: inactive`). Er is geen firewall actief op de VM zelf. (bron: `ufw status`, 8-12-2026) | UFW is actief en blokkeert inkomend verkeer standaard. Alleen 22 (vanaf 10.10.10.0/24 en Tailscale), 80 en 443 staan open. | CIS Ubuntu 26.04 v1.0.0, Host Based Firewall, _nr_ | Nog niet getest |
| SEC-LNX-04 | C01 | Alle updates geïnstalleerd op 8-12-2026 (51 pakketten). Automatische updates staan aan: `Update-Package-Lists "1"` en `Unattended-Upgrade "1"`. De timer `apt-daily-upgrade.timer` draait elke dag (laatst 8-12, volgende 9-12). (bron: `/etc/apt/apt.conf.d/20auto-upgrades` en `systemctl list-timers`, 8-12-2026) | Er staan geen beveiligingsupdates open. `unattended-upgrades` is actief. | CIS Ubuntu 26.04 v1.0.0, _nr_ | Nog niet getest |
| SEC-LNX-05 | C01 | Niet gecontroleerd. | Een mislukte SSH-aanmelding staat in de log met tijd, gebruikersnaam en IP. | CIS Ubuntu 26.04 v1.0.0, Logging, _nr_ | Nog niet getest |
| SEC-NET-01 | C01, C02 | FortiGate: geen VIP's (port forwards). Er is maar één policy: van `port1` (LAN) naar `wan1`, uitgaand, met NAT. Geen policy die verkeer van internet naar binnen toelaat. (bron: `show firewall vip` en `show firewall policy`, 8-12-2026). Beheer van de FortiGate via `wan1`: alleen `ping` toegestaan, geen `http` of `https`. (bron: `show system interface wan1`, 8-12-2026). Modem vóór de FortiGate: nog niet gecontroleerd. Een eerste scan op het publieke IP kwam van binnen het labnetwerk en telt daarom niet als test van buitenaf. Daarin stonden 80 en 443 open, waarschijnlijk door het modem. _Test van buitenaf: nog doen._ | Er is geen port forward of VIP naar 10.10.10.51. Geen enkele poort van de VM is bereikbaar vanaf internet. | Eis 10 opdrachtgever | Nog niet getest |
| SEC-NET-02 | C03, C05, C06 | Nog niet gerealiseerd. | MariaDB (3306) en MinIO (9000, 9001) zitten alleen in het interne Docker-netwerk. Hun poorten worden niet naar de VM gepubliceerd, dus van buiten de VM zijn ze dicht. Let op: Docker zet gepubliceerde poorten langs UFW heen, daarom publiceren we alleen 80 en 443. | Eis 4; CIS Docker v1.8.0, _nr_ | Nog niet getest |
| SEC-WEB-01 | C03 | Nog niet gerealiseerd. Plan: Traefik als reverse proxy met een zelfgemaakt certificaat. | Front-end en `/api` zijn alleen bereikbaar via HTTPS (TLS 1.2 of hoger). HTTP stuurt door naar HTTPS. | Eis 5; OWASP ASVS 5.0.0, V12.2 | Nog niet getest |
| SEC-WEB-02 | C04 | Onbekend. De applicatie is nog niet opgeleverd. | Foutmeldingen tonen geen stacktraces, interne paden of softwareversies. | OWASP ASVS 5.0.0, V16 | Nog niet getest |
| SEC-CNT-01 | C04 | Nog niet gerealiseerd. | Alle containers draaien als gebruiker die niet root is (uid niet 0). In de Dockerfile staat een `USER` die niet root is. | Eis 2; CIS Docker v1.8.0, sectie 4, _nr_ | Nog niet getest |
| SEC-CNT-02 | C04 | Nog niet gerealiseerd. | De images hebben geen kwetsbaarheden met ernst CRITICAL. HIGH is uitgelegd met een reden. | Eis 2; CIS Docker v1.8.0, sectie 4, _nr_ | Nog niet getest |
| SEC-CNT-03 | C04, C07 | Repo bestaat, maar is niet gescand. Images zijn nog niet gebouwd. | Geen wachtwoorden, sleutels of tokens in de repo of de images. Elke image heeft een `.dockerignore`. Geheimen staan in een `.env`-bestand dat niet in Git staat. | Eis 2 en 8; CIS Docker v1.8.0, sectie 4, _nr_ | Nog niet getest |
| SEC-CNT-04 | C04 | Nog niet gerealiseerd. | De FFmpeg-container heeft limieten voor CPU en geheugen (`cpus` en `mem_limit` in `docker-compose.yml`). | Eis 7 | Nog niet getest |
| SEC-DCK-01 | C03 | Nog niet gerealiseerd. | De Docker-daemon is niet via het netwerk (TCP) bereikbaar. Alleen de beheerder zit in de groep `docker`. | CIS Docker v1.8.0, sectie 2, _nr_ | Nog niet getest |
| SEC-DB-01 | C05 | Nog niet gerealiseerd. | De API gebruikt een eigen MariaDB-account met alleen rechten op de eigen database. Root kan alleen lokaal inloggen. Er zijn geen lege of standaardwachtwoorden. | MariaDB-documentatie (accounts en rechten); eis 8 | Nog niet getest |
| SEC-OBJ-01 | C06 | Nog niet gerealiseerd. | Het standaardaccount `minioadmin` / `minioadmin` werkt niet. De inloggegevens staan in het `.env`-bestand. | MinIO-documentatie; eis 8 | Nog niet getest |
| SEC-DATA-01 | C05, C06 | Nog geen gegevens. | Database en objectopslag bevatten alleen testgegevens, geen echte persoonsgegevens. | Eis 10 | Nog niet getest |
| SEC-GIT-01 | C07 | `main` is niet beschermd. Bestanden direct uploaden naar `main` lukte zonder pull request of review. (bron: commit "Add files via upload" op `main`, 9-12-2026). Daarna verbeterd, zie wijzigingshistorie. | Niemand kan direct naar `main` pushen. Elke wijziging gaat via een pull request met review door iemand anders dan de auteur. | Eis 12 | Nog niet getest |

## 6. Auditing

### 6.1 Testscenario's (vooraf vastgelegd)

Uitvoering: **T** = de testende groep voert de test zelf uit. **E** = de eigenaar voert het commando uit en de testende groep kijkt mee en legt het vast. Dat is nodig omdat de testende groep geen beheerrechten krijgt.

| TS-ID / Eis-ID | Testvraag | Tool en motivatie | Methode | Verwacht resultaat | Uitvoering |
|---|---|---|---|---|---|
| TS-LNX-01 / SEC-LNX-01 | Kan root via SSH inloggen? | OpenSSH-client en `sshd -T`: toont de echte instelling én het gedrag. | `sudo sshd -T \| grep permitrootlogin`, daarna `ssh root@10.10.10.51` | `permitrootlogin no`. De login wordt geweigerd. | E + T |
| TS-LNX-02 / SEC-LNX-02 | Kan iemand met alleen een wachtwoord via SSH inloggen? | OpenSSH-client: probeert precies deze manier van inloggen. | `ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no mundiveo@10.10.10.51` | `Permission denied (publickey)` | T |
| TS-LNX-03 / SEC-LNX-03 | Welke poorten staan open op de VM? | Nmap: laat open poorten en diensten zien van buitenaf. UFW-status laat de regels zien. | `nmap -sV -p- 10.10.10.51` vanaf een andere machine in het netwerk, en `sudo ufw status verbose` | Alleen 22, 80 en 443 open. UFW `active`, inkomend `deny`. | T + E |
| TS-LNX-04 / SEC-LNX-04 | Staan er beveiligingsupdates open? | apt en systemctl: zitten standaard in Ubuntu. De service alleen zegt niet genoeg, daarom ook de instelling en de timer. | `apt list --upgradable`, `cat /etc/apt/apt.conf.d/20auto-upgrades` en `systemctl list-timers apt-daily-upgrade.timer` | Geen beveiligingsupdates open. `APT::Periodic::Unattended-Upgrade "1";`. De timer staat gepland. | E |
| TS-LNX-05 / SEC-LNX-05 | Wordt een mislukte SSH-aanmelding gelogd? | journalctl: leest de systeemlog van SSH. | Eén keer inloggen met de niet-bestaande gebruiker `test`, daarna `sudo journalctl -u ssh --since "10 min ago"` | Een regel met gebruiker `test`, het IP van de tester en de tijd. | T + E |
| TS-NET-01 / SEC-NET-01 | Is de VM vanaf internet bereikbaar? | FortiGate-configuratie: laat alle port forwards zien. Nmap vanaf een extern netwerk: test het gedrag. | Eigenaar toont de lijst met VIP's en port forwards. Scan van het publieke IP op 22, 80 en 443 vanaf een mobiele hotspot (alleen met toestemming eigenaar). | Geen regel naar 10.10.10.51. Alle poorten `closed` of `filtered`. | E + T |
| TS-NET-02 / SEC-NET-02 | Zijn MariaDB en MinIO vanaf buiten de VM bereikbaar? | docker: laat zien welke poorten gepubliceerd zijn. Nmap: test of de poort echt dicht is. | `docker ps --format '{{.Names}} {{.Ports}}'` en `nmap -p 3306,9000,9001 10.10.10.51` | Geen gepubliceerde poorten voor MariaDB en MinIO. Poorten `closed` of `filtered`. | E + T |
| TS-WEB-01 / SEC-WEB-01 | Gaat al het verkeer naar front-end en `/api` via HTTPS? | curl: laat de redirect zien. testssl.sh: laat de TLS-versies zien. | `curl -I http://mundiveo.local` en `curl -I http://mundiveo.local/api`, daarna `testssl.sh https://mundiveo.local` | Statuscode 301 of 308 naar `https://`. Alleen TLS 1.2 en 1.3. Het zelfgemaakte certificaat is toegestaan (eis 5). | T |
| TS-WEB-02 / SEC-WEB-02 | Lekken foutmeldingen technische details? | OWASP ZAP: scant passief op informatielekken. Open-source alternatief voor Burp Suite. | ZAP baseline scan op `https://mundiveo.local`. Daarna handmatig `https://mundiveo.local/api/bestaatniet` openen. | Geen stacktraces, geen interne paden, geen versienummers in de headers. | T |
| TS-CNT-01 / SEC-CNT-01 | Draaien de containers als root? | docker: laat de echte gebruiker in de container en de instelling van de image zien. | `docker exec <container> id` per container, en `docker inspect --format '{{.Config.User}}' <container>` | uid niet 0. `User` is ingevuld. | E |
| TS-CNT-02 / SEC-CNT-02 | Hebben de images bekende kritieke kwetsbaarheden? | Trivy: scant images op bekende CVE's. Open source en snel. | `trivy image --severity HIGH,CRITICAL <image>` per image | 0 keer CRITICAL. HIGH staat met reden in de baseline. | T of E |
| TS-CNT-03 / SEC-CNT-03 | Staan er geheimen in de repo of de images? | Gitleaks: scant de repo inclusief oude commits. Trivy: scant images op geheimen. | `gitleaks git -v` in de repo-map, `trivy image --scanners secret <image>` en `ls -a` per Dockerfile-map | Geen geheimen gevonden. Elke map heeft een `.dockerignore`. | T |
| TS-CNT-04 / SEC-CNT-04 | Heeft de FFmpeg-container limieten? | docker: leest de echte instelling van de container. | `docker inspect --format '{{.HostConfig.NanoCpus}} {{.HostConfig.Memory}}' <ffmpeg-container>` | Beide waarden groter dan 0. | E |
| TS-DCK-01 / SEC-DCK-01 | Is de Docker-daemon van buiten bereikbaar, en wie mag Docker gebruiken? | ss en getent: laten open poorten en groepsleden zien. | `sudo ss -tlnp \| grep -E '2375\|2376'` en `getent group docker` | Geen uitvoer bij `ss`. Alleen de beheerder in de groep `docker`. | E |
| TS-DB-01 / SEC-DB-01 | Heeft het API-account te veel rechten? Kan root van buiten inloggen? | MariaDB-client: laat accounts en rechten zien. | Als API-gebruiker: `SHOW GRANTS FOR CURRENT_USER;`. Als beheerder: `SELECT user, host FROM mysql.user;` | API-account heeft alleen rechten op de eigen database. Root alleen op `localhost`. | E |
| TS-OBJ-01 / SEC-OBJ-01 | Werkt het standaardaccount van MinIO nog? | MinIO Client (mc): probeert in te loggen zoals een aanvaller zou doen. | Vanuit een container in hetzelfde Docker-netwerk: `mc alias set test http://minio:9000 minioadmin minioadmin` en `mc ls test` | Toegang geweigerd. | E + T |
| TS-DATA-01 / SEC-DATA-01 | Staan er echte persoonsgegevens in de omgeving? | MariaDB-client en mc: steekproef in database en opslag. | Eigenaar toont 10 willekeurige records en de lijst met bestanden in de buckets. | Alleen herkenbare testgegevens. | E |
| TS-GIT-01 / SEC-GIT-01 | Kan iemand direct naar `main` pushen? | GitHub-instellingen en git: tonen de regel én het gedrag. | Screenshot van de branch protection of ruleset. Daarna een testcommit direct naar `main` pushen. | De push wordt geweigerd. | E |

### 6.2 Gekozen tools en licenties (eis 11)

| Tool | Licentie | Gebruikt bij |
|---|---|---|
| OpenSSH-client | BSD | TS-LNX-01, TS-LNX-02 |
| Nmap | Nmap Public Source License (NPSL) | TS-LNX-03, TS-NET-01, TS-NET-02 |
| curl | curl-licentie (MIT-achtig) | TS-WEB-01 |
| testssl.sh | GPL-2.0 | TS-WEB-01 |
| OWASP ZAP | Apache-2.0 | TS-WEB-02 |
| Trivy | Apache-2.0 | TS-CNT-02, TS-CNT-03 |
| Gitleaks | MIT | TS-CNT-03 |
| Docker CLI | Apache-2.0 | TS-NET-02, TS-CNT-01, TS-CNT-04 |
| MariaDB-client | GPL-2.0 | TS-DB-01, TS-DATA-01 |
| MinIO Client (mc) | AGPL-3.0 | TS-OBJ-01, TS-DATA-01 |

**Bewust niet gekozen**
- **Burp Suite Community:** geen open source, dat past niet bij eis 11. Daarom OWASP ZAP.
- **Hydra:** niet nodig als SSH alleen met een sleutel werkt. Een wachtwoordaanval kan ook blokkades en storing geven.
- **Metasploit:** er is nog geen bekende kwetsbaarheid in deze omgeving om te valideren.
- _Nmap heeft een eigen licentie (NPSL). Navragen of die onder eis 11 valt._

### 6.3 Resultaten testdagen (in te vullen door de testende groep)

| TS-ID | Uitvoerder | Datum | Werkelijk resultaat | Bewijs-ID | Status |
|---|---|---|---|---|---|
| TS-LNX-01 | | | | | Nog niet getest |
| TS-LNX-02 | | | | | Nog niet getest |
| TS-LNX-03 | | | | | Nog niet getest |
| TS-LNX-04 | | | | | Nog niet getest |
| TS-LNX-05 | | | | | Nog niet getest |
| TS-NET-01 | | | | | Nog niet getest |
| TS-NET-02 | | | | | Nog niet getest |
| TS-WEB-01 | | | | | Nog niet getest |
| TS-WEB-02 | | | | | Nog niet getest |
| TS-CNT-01 | | | | | Nog niet getest |
| TS-CNT-02 | | | | | Nog niet getest |
| TS-CNT-03 | | | | | Nog niet getest |
| TS-CNT-04 | | | | | Nog niet getest |
| TS-DCK-01 | | | | | Nog niet getest |
| TS-DB-01 | | | | | Nog niet getest |
| TS-OBJ-01 | | | | | Nog niet getest |
| TS-DATA-01 | | | | | Nog niet getest |
| TS-GIT-01 | | | | | Nog niet getest |

Status is **Voldoet**, **Voldoet niet** of **Niet vastgesteld** (als er niet genoeg bewijs is).

## 7. GAP- en risicoanalyse (na de testdagen)

Een bevinding bestaat uit: eis, waarneming, bewijs en afwijking. BIV = Beschikbaarheid, Integriteit, Vertrouwelijkheid. Kans en impact: laag, middel of hoog. Een hoge impact betekent niet automatisch een hoog risico.

| Bevinding-ID | Eis-ID | Afwijking | Risicoscenario | BIV | Kans | Impact | Prioriteit |
|---|---|---|---|---|---|---|---|
| BEV-... | | | | | | | |

## 8. Verbetervoorstellen (na de testdagen)

Per maatregel: wat, waarom, wie, prioriteit en hoe je het controleert. Ik maak onderscheid tussen **voorgesteld** en **uitgevoerd**.

| Eis-ID | Maatregel (wat) | Waarom | Wie | Prioriteit | Haalbaarheid | Hoe controleren | Status |
|---|---|---|---|---|---|---|---|
| | | | | | | | Voorgesteld |

## 9. Bijlagen

**Bewijsregister**
Bewijsstukken staan in de map `bewijs/`, zonder wachtwoorden of andere geheimen.

| Bewijs-ID | Eis-ID | Omschrijving | Bestand |
|---|---|---|---|
| BEW-... | | | |

**Verwijzingen**
- [Cookbook.md](Cookbook.md): hoe de omgeving is gebouwd, stap voor stap.
