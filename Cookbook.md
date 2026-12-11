# Cookbook: Mundiveo infrastructuur

<!-- Tips: Schrijf dit cookbook TIJDENS het werken, niet achteraf.
Zet commando's als tekst (zodat ze te kopiëren zijn) en gebruik alleen eigen screenshots.
Opmerkingen zoals deze zie je niet op GitHub. Verwijder ze gerust. -->

## Status

| Onderdeel | Status |
|---|---|
| Stap 1: GitHub-repo en ruleset | Klaar |
| Stap 2 t/m 2c: VM, Ubuntu, updates | Klaar |
| Stap 2d: schijf, ISO, vast IP | Schijf klaar, ISO en vast IP nog doen |
| Stap 3 t/m 8: Docker Compose, reverse proxy, opslag, FFmpeg, nulmeting | Nog te bouwen |
| Hoofdstuk 5, 7 en 9: analyse, resultaten, reflectie | Na het bouwen |
| Hoofdstuk 8: securityadvies | Na de testdagen (januari) |

## 1. Basisgegevens

| | |
|---|---|
| Titel project | Mundiveo infrastructuur |
| Naam student | Job Petersen |
| Opleiding | MBO ICT, Gilde Opleidingen |
| Kerntaak / werkproces | P2-K2-W1 _(controleren bij docent)_ |
| Type lab | DevOps / Linux (Proxmox, Docker) |
| Datum | 8 december 2026 |
| Versie | 1.0 |

## 2. Introductie

**Wat ga ik doen?**
Ik bouw een testomgeving voor Mundiveo. Ik maak een Linux-VM op Proxmox. Daarin draait Docker Compose met de front-end, de API, MariaDB, MinIO en FFmpeg.

**Wat is de context?**
Dit is een opdracht van Gilde Opleidingen voor de klant Mundiveo. We werken met z'n drieën: Jan en Luuk zijn de developers, ik ben de IT'er en bouw de infrastructuur. Mundiveo wil testen hoe hun containers (front-end, API, database, objectopslag en FFmpeg) samenwerken.

**Wat is het doel?**
Een omgeving die iemand anders met mijn stappen opnieuw kan opbouwen. Daarna test ik de omgeving op security.

## 3. Requirements

| Onderdeel | Versie | Licentie |
|---|---|---|
| Proxmox VE | 9.2.20 | AGPL-3.0 |
| Ubuntu Server | 26.04.1 LTS | Open source (o.a. GPL) |
| Docker | _invullen_ | _invullen_ |
| Docker Compose | _invullen_ | Apache-2.0 |
| Traefik (reverse proxy) | _invullen_ | MIT |
| MariaDB | _invullen_ | GPLv2 |
| MinIO | _invullen_ | _invullen_ |
| FFmpeg | _invullen_ | _invullen_ |
| Nmap (op mijn laptop) | 7.80 | Nmap-licentie (aangepaste GPLv2) |
| Trivy | _invullen_ | _invullen_ |
| Gitleaks | _invullen_ | _invullen_ |

**Systeem:** VM `Mundiv-k3s` met 4 vCPU, 11444 MiB RAM en 60 GiB schijf. IP-adres: 10.10.10.51 (_vast maken, zie stap 2d_).
**Accounts:** GitHub.

## 4. Stappenplan

<!-- Elke stap heeft dezelfde 5 onderdelen: titel, actie, commando, screenshot, waarom. -->

### Stap 1: GitHub-repo opzetten (eis 12)
**Actie:** Ik heb op GitHub de repo `jobpetersen/mundiveo-infrastructuur` gemaakt (public, licentie AGPL-3.0, met README). Op de branch `feature/mappenstructuur` heb ik de mappen `deploy/` en `docs/ai-provenance/` gemaakt en pull request #1 geopend. Op 9-12-2026 heb ik `Cookbook.md` en `Security-Baseline.md` geüpload. Daarna heb ik `main` beschermd met een ruleset, zodat elke wijziging via een pull request met review gaat.
**Stappen (webinterface):**
1. `+` → **New repository** → naam `mundiveo-infrastructuur`, **Add a README file**, licentie AGPL-3.0 → **Create repository**.
2. **Settings → Collaborators → Add people**: Jan en Luuk toevoegen.
3. **Settings → Rules → Rulesets → New branch ruleset**: target de default branch (`main`), **Require a pull request before merging** met 1 goedkeuring, **Block force pushes** en **Restrict deletions** aan. Bypass-lijst leeg, dus de regel geldt ook voor mij. Ruleset-naam: `main beschermen`.
4. Wijzigingen: **Add file → Upload files** → **Create a new branch for this commit and start a pull request** → reviewer kiezen → na goedkeuring **Merge**.

**Hetzelfde met git:**
```bash
git clone https://github.com/jobpetersen/mundiveo-infrastructuur.git
cd mundiveo-infrastructuur
git checkout -b docs/naam-van-de-wijziging
git add .
git commit -m "Korte beschrijving"
git push -u origin docs/naam-van-de-wijziging
```
**Screenshot:**
![repo](screenshots/01-repo.png)
![ruleset](screenshots/01-ruleset.png)
![merge geblokkeerd](screenshots/01-merge-blocked.png)
**Waarom?** Eis 12: iemand anders dan de auteur reviewt elke wijziging. Zo komt er geen fout of geheim ongezien in `main`. Elke PR krijgt een AI-disclosure. De AI-gesprekken komen in `docs/ai-provenance/`.

### Stap 2: VM maken op Proxmox (eis 1)
**Actie:** Ik heb op mijn eigen Proxmox-server (versie 9.2.20) een VM gemaakt met de wizard "Create VM". Dit zijn de instellingen:

| Instelling | Waarde |
|---|---|
| Node | proxmox |
| VM ID | 103 |
| Naam | Mundiv-k3s |
| ISO | ubuntu-26.04.1-live-server-amd64.iso (opslag `ssd-backup`) |
| Guest OS | Linux, 7.x - 2.6 Kernel |
| Machine / BIOS | i440fx / SeaBIOS |
| SCSI-controller | VirtIO SCSI single |
| QEMU Agent | aan |
| Schijf | 60 GiB op `local-lvm`, raw, IO thread aan |
| CPU | 1 socket, 4 cores, type `host` |
| RAM | 11444 MiB (meer dan de 8 GB uit eis 1) |
| Netwerk | VirtIO op `vmbr0`, firewall aan, geen VLAN |

**Commando:** Ik gebruikte de webinterface. Dit is hetzelfde in de Proxmox-terminal (volgens het Confirm-scherm):
```bash
qm create 103 --name Mundiv-k3s --ostype l26 --sockets 1 --cores 4 --cpu host --memory 11444 --agent 1 \
  --scsihw virtio-scsi-single --scsi0 local-lvm:60,iothread=on \
  --ide2 ssd-backup:iso/ubuntu-26.04.1-live-server-amd64.iso,media=cdrom \
  --net0 virtio,bridge=vmbr0,firewall=1
```
**Screenshot:** ![stap 2](screenshots/02-proxmox-vm-confirm.png)
**Waarom?** Eis 1 laat mij zelf een hypervisor kiezen. Ik heb Proxmox al draaien, dus ik gebruik die. Ubuntu Server LTS krijgt lang updates en is licht. Ik geef 4 cores en 11444 MiB RAM omdat de app, MariaDB, MinIO en FFmpeg straks samen op deze VM draaien. 60 GiB is genoeg voor images en opslag. De QEMU Agent staat aan zodat Proxmox het IP-adres van de VM kan zien.

### Stap 2b: Ubuntu Server installeren (eis 1)
**Actie:** Ik heb de VM gestart en de Ubuntu-installer gevolgd in de Proxmox-console. Dit zijn mijn keuzes:

| Onderdeel | Keuze |
|---|---|
| Taal en toetsenbord | English, English (US) |
| Type installatie | Ubuntu Server (niet minimized), geen third-party drivers |
| Netwerk | `ens18` via DHCP |
| Proxy | geen |
| Mirror | `http://nl.archive.ubuntu.com/ubuntu/` |
| Opslag | hele schijf (60 GB), LVM, geen encryptie |
| Servernaam | `mundiveo-k3s` |
| Gebruiker | `mundiveo` |
| Ubuntu Pro | overgeslagen |
| SSH | OpenSSH server aan, wachtwoord-login aan |

Na de installatie heb ik een Proxmox-snapshot gemaakt (`mundiveo-1`, beschrijving "leeg"). Daarna heb ik vanaf mijn pc met SSH ingelogd.
**Commando:**
```bash
ssh mundiveo@10.10.10.52
lsb_release -a
ip a
```
**Resultaat:** Ubuntu 26.04.1 LTS (`resolute`), kernel 7.0.0-48-generic, IP `10.10.10.52/24` op `ens18`.
**Screenshot:**
![installer opslag](screenshots/02b-installer-opslag.png)
![installer ssh](screenshots/02b-installer-ssh.png)
![snapshot](screenshots/02b-snapshot.png)
![ubuntu versie](screenshots/02b-ubuntu-versie.png)
![ip](screenshots/02b-ip.png)
**Waarom?** Een server zonder desktop heeft minder pakketten, dus minder om aan te vallen. Met SSH kan ik commando's kopiëren en plakken. De snapshot is een schoon punt waar ik altijd naar terug kan.

### Stap 2c: Updaten en QEMU Guest Agent
**Actie:** Ik heb alle updates geïnstalleerd en daarna de QEMU Guest Agent.
**Commando:**
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent
sudo systemctl status qemu-guest-agent
```
**Resultaat:** 51 pakketten bijgewerkt. De agent staat op `active (running)`.
**Screenshot:**
![updates](screenshots/02c-updates.png)
![agent installeren](screenshots/02c-agent-installeren.png)
![agent status](screenshots/02c-agent-status.png)
**Waarom?** Updates sluiten bekende gaten. De agent laat Proxmox het IP van de VM zien en helpt bij snapshots.

### Stap 2d: Schijf uitbreiden, ISO loskoppelen en vast IP
**Actie:** De installer gaf `/` maar 28 GB van de 60 GB. Ik heb de logische volume uitgebreid naar de rest van de schijf. _Nog doen: de ISO loskoppelen (Hardware, CD/DVD Drive, Do not use any media) en een vast IP-adres zetten met netplan, want het IP veranderde bij elke herstart._
**Commando:**
```bash
df -h /
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
ip a
```
**Resultaat:** `/` ging van 29 GB naar 57 GB (48 GB vrij, 14% gebruikt).
**Screenshot:**
![schijf uitgebreid](screenshots/02d-schijf-uitgebreid.png)
![df na uitbreiding](screenshots/02d-df.png)

**Vast IP (netplan):** _Nog uitvoeren. Gateway en DNS komen uit `ip route | grep default` en `resolvectl status`._
```bash
sudo tee /etc/netplan/99-static-ip.yaml <<'EOF'
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 10.10.10.51/24
      routes:
        - to: default
          via: 10.10.10.1
      nameservers:
        addresses:
          - 192.168.100.1
EOF
sudo chmod 600 /etc/netplan/99-static-ip.yaml
sudo netplan try
ip a
sudo reboot
```
**Screenshot:** _volgt zodra het vaste IP is ingesteld_
**Waarom?** Docker-images, MariaDB en MinIO hebben ruimte nodig. Een vast IP voorkomt dat de omgeving breekt als het adres verandert.

### Stap 3: Docker en Docker Compose installeren (eis 2)
**Actie:** _Docker en Docker Compose op de VM installeren. Jan en Luuk schrijven per onderdeel een Dockerfile: multi-stage build, `.dockerignore`, een `USER` die niet root is, en geen geheimen._
**Commando:**
```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker mundiveo
docker compose version
```
**Screenshot:** _volgt zodra deze stap klaar is_
**Waarom?** _Kleine images zijn sneller en hebben minder aanvalsoppervlak._

### Stap 4: Alles in één docker-compose.yml (eis 3 en 4)
**Actie:** _Kubernetes is voor onze groep niet verplicht (afgestemd met de docent). Alle onderdelen staan in één `docker-compose.yml` in de map `deploy/`. Containers praten met elkaar via hun servicenaam, bijvoorbeeld `mariadb` en `minio`._
**Commando:**
```bash
cd deploy
docker compose up -d
docker compose ps
```
**Screenshot:** _volgt zodra deze stap klaar is_
**Waarom?** _Docker Compose is simpeler dan Kubernetes en genoeg voor één server. Servicenamen blijven werken als een container een nieuw IP krijgt._

### Stap 5: Reverse proxy met HTTPS (eis 5)
**Actie:** _Traefik draait als container en stuurt verkeer naar de front-end en naar `/api`. Ik gebruik een zelfgemaakt certificaat. Alleen Traefik publiceert poorten (80 en 443)._
**Commando:**
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=mundiveo.local"
docker compose up -d
curl -kI https://mundiveo.local
```
**Screenshot:** _volgt zodra deze stap klaar is_
**Waarom?** _Eén voordeur voor de hele app, altijd via HTTPS. Let op: Docker zet gepubliceerde poorten langs UFW heen, daarom publiceer ik alleen 80 en 443._

### Stap 6: Database en video-opslag (eis 6 en 8)
**Actie:** _MariaDB en MinIO als containers, met een Docker-volume zodat de data bewaard blijft. Wachtwoorden staan in `.env`. Dat bestand staat in `.gitignore`; in Git staat alleen `.env.example` zonder echte wachtwoorden._
**Commando:**
```bash
cp .env.example .env
docker compose up -d
docker volume ls
```
**Screenshot:** _volgt zodra deze stap klaar is_
**Waarom?** _Data blijft bewaard als een container opnieuw start. Geen geheimen in de repo._
**Waarom MariaDB?** _Eis 6 noemt PostgreSQL. Leg hier uit waarom ik MariaDB kies en met wie ik dat heb afgestemd (klant, docent, developers)._

### Stap 7: FFmpeg-container met limieten (eis 7)
**Actie:** _FFmpeg draait als eigen container met limieten voor CPU en geheugen (`cpus` en `mem_limit` in `docker-compose.yml`)._
**Commando:**
```bash
docker compose up -d
docker stats --no-stream
```
**Screenshot:** _volgt zodra deze stap klaar is_
**Waarom?** _Limieten voorkomen dat één video de hele VM vol trekt._

### Stap 8: Security testen (eis 9 en 10)
**Actie:** _Eigen nulmeting voor de testdagen. De eisen (SEC-...) en testscenario's (TS-...) staan in [Security-Baseline.md](Security-Baseline.md). De officiële audit doet een andere groep op 15 en 22 januari 2027._
**Commando:**
```bash
nmap -sV -p- IP-VAN-DE-VM -oN scan.txt
trivy image mundiveo-frontend
gitleaks detect --source .
```
**Screenshot:** _volgt zodra deze stap klaar is_
**Waarom?** _Ik wil weten of de VM van buitenaf bereikbaar is, of er bekende kwetsbaarheden in de images zitten en of er geheimen in de repo staan._

## 5. Analyse en bevindingen

- **Netwerkgegevens:** _open poorten, services_
- **Scanresultaten (Trivy):** _kwetsbaarheden in de images_
- **Repo (Gitleaks):** _geheimen gevonden of niet_
- **Interpretatie:** _waarom is een bevinding normaal of een risico?_

## 6. Problemen en troubleshooting

| Probleem | Oorzaak of onderzoek | Oplossing | Controle |
|---|---|---|---|
| Root-schijf is maar 28 GB van de 60 GB | Het installer-scherm en `df -h /` laten 28 GB zien. De installer gebruikt standaard de helft van de LVM-groep. | `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` | `df -h /` toont 57 GB, waarvan 48 GB vrij |
| IP veranderde steeds: .51 in de installer, .52 na de installatie en weer .51 na een herstart | Het IP komt van DHCP en is dus niet vast. | Vast IP in netplan (gateway 10.10.10.1, DNS 192.168.100.1) _(nog doen)_ | `ip a` toont na een herstart hetzelfde IP _(nog controleren)_ |
| Cookbook en baseline kwamen direct op `main` in plaats van via een pull request | Bij het uploaden koos ik "Commit directly to the main branch". GitHub hield dat niet tegen, dus `main` was niet beschermd. | Ruleset `main beschermen` op `main`: pull request met 1 goedkeuring verplicht, bypass-lijst leeg (9-12-2026) | Direct uploaden naar `main` lukt niet meer _(nog controleren)_ |
| ISO bleef gekoppeld na de installatie | Ik vergat het CD/DVD-station los te koppelen. | Hardware, CD/DVD Drive, Do not use any media _(nog doen)_ | De Hardware-tab toont geen ISO meer _(nog controleren)_ |

## 7. Resultaten

- [x] 1. VM met Linux en 8 GB RAM of meer
- [ ] 2. Dockerfiles: kleine images, `.dockerignore`, geen root, geen geheimen
- [x] 3. Kubernetes: niet verplicht (afgestemd met de docent), we gebruiken Docker Compose
- [ ] 4. Containers praten via servicenamen
- [ ] 5. Reverse proxy (Traefik) naar front-end en `/api`, eigen certificaat
- [ ] 6. Persistente opslag (MariaDB en MinIO)
- [ ] 7. FFmpeg-container met limieten
- [ ] 8. Instellingen in `.env` (niet in Git), geen geheimen in de repo
- [ ] 9. Tests zijn te herhalen met commando's of scripts
- [ ] 10. VM en cluster niet bereikbaar vanaf internet, alleen testgegevens
- [ ] 11. Alleen opensource-tools, licentie vastgelegd
- [ ] 12. Branches en pull requests, review door een ander, AI-disclosure
- [ ] 13. README, runbook en commentaar in `docker-compose.yml`
- [ ] 14. (Kan) Nieuwe component toevoegbaar met een nieuw manifest

## 8. Securityadvies

De volledige risicoanalyse en verbetervoorstellen staan in hoofdstuk 7 en 8 van [Security-Baseline.md](Security-Baseline.md). Die vul ik in na de testdagen. Hieronder alleen een korte samenvatting.

| Bevinding | Risico | Prioriteit | Maatregel |
|---|---|---|---|
| _bijv. poort open_ | _wat kan er misgaan?_ | Hoog / Midden / Laag | _wat moet er gebeuren?_ |

## 9. Conclusie en reflectie

**SMART**
- **Specifiek:** _wat wilde ik bereiken?_
- **Meetbaar:** _hoe heb ik het resultaat gecontroleerd?_
- **Acceptabel:** _sloot het aan op de opdracht?_
- **Realistisch:** _waren de tools en stappen haalbaar?_
- **Tijdgebonden:** _wanneer moest het klaar zijn?_

**STARR**
- **Situatie:** _in welke context voerde ik de opdracht uit?_
- **Taak:** _wat was mijn verantwoordelijkheid?_
- **Actie:** _welke stappen heb ik uitgevoerd?_
- **Resultaat:** _wat heeft mijn aanpak opgeleverd?_
- **Reflectie:** _wat doe ik de volgende keer anders?_

## 10. Bijlagen

```text
mundiveo-infrastructuur/
├── README.md
├── Cookbook.md
├── deploy/            (docker-compose.yml, README en runbook)
├── docs/
│   └── ai-provenance/ (AI-gesprekken per PR)
├── screenshots/
└── results/           (scanresultaten)
```
