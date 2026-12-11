# Storingsmelder

Cloud computing — Jorne

Een webapplicatie waarmee je storingen meldt, bekijkt en afsluit.
De applicatie kan zowel met Docker Compose als met Kubernetes
uitgevoerd worden.

Docker Compose gebruikt een named volume voor de databaseopslag.
Kubernetes gebruikt een PersistentVolumeClaim, ConfigMaps en Secrets.

## Vereisten

- Git
- Docker Desktop, gestart en ingesteld op Linux-containers
- Een vrije lokale poort 8000
- Voor Kubernetes: een actief Kubernetes-cluster en kubectl

De onderstaande commando's zijn bedoeld voor PowerShell.

## Vanaf nul starten

### 1. Repository klonen

```powershell
git clone https://github.com/Jornevw/cloud-computing.git
cd cloud-computing
```

### 2. Lokale instellingen invullen

Maak een lokaal configuratiebestand:

```powershell
Copy-Item .env.example .env
notepad .env
```

Vul voor deze drie variabelen een eigen waarde in:

```text
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
```

Laat geen waarden leeg. Gebruik voor de gebruikersnaam en
databasenaam letters, cijfers en underscores. Kies een lang,
uniek wachtwoord met letters en cijfers.

Omdat het wachtwoord rechtstreeks in een verbindings-URL
wordt gebruikt, vermijden we hier speciale tekens die
URL-encoding vereisen.

Sla het bestand op. Het echte `.env`-bestand blijft lokaal
en wordt door `.gitignore` en `.dockerignore` uitgesloten.
`.env.example` bevat alleen de variabelenamen met lege waarden.

### 3. Applicatie en database starten

```powershell
docker compose up -d --build
```

Compose bouwt de applicatie vanuit de Dockerfile en start
beide containers. Het databasevolume wordt automatisch
aangemaakt. Bij de eerste start kan het even duren voordat
PostgreSQL klaar is.

Open de applicatie op http://localhost:8000.

### 4. Werking controleren

```powershell
docker compose ps
curl.exe http://localhost:8000/health
```

De healthcheck hoort dit te tonen:

```json
{"opslag":"PostgreSQL","status":"ok"}
```

Is de applicatie nog niet bereikbaar, wacht dan enkele
seconden en probeer opnieuw. Bekijk bij problemen de logs:

```powershell
docker compose logs web db
```

## Werking van de containers

De webcontainer luistert op poort 8000. Compose maakt deze
bereikbaar op poort 8000 van de computer.

De applicatie verbindt met PostgreSQL via de servicenaam
`db` op poort 5432. Deze databasepoort wordt niet
gepubliceerd op de computer.

`depends_on` bepaalt de startvolgorde, maar wacht in deze
configuratie niet totdat PostgreSQL verbindingen accepteert.

`restart: unless-stopped` laat de webcontainer opnieuw
starten als de applicatie door een opstartfout stopt.

## Gegevens bewaren met Docker Compose

PostgreSQL 18 bewaart zijn gegevens in het named volume
`postgres-data`, gekoppeld aan `/var/lib/postgresql`.

Containers stoppen en verwijderen:

```powershell
docker compose down
```

Opnieuw starten:

```powershell
docker compose up -d
```

Het databasevolume blijft hierbij behouden. Dit is getest
met de melding `Bewaarproef opdracht 1`: na het verwijderen
en opnieuw aanmaken van de containers stond de melding
nog in de lijst.

Let op: `docker compose down -v` verwijdert ook het
databasevolume en de opgeslagen meldingen.

De PostgreSQL-instellingen uit `.env` worden gebruikt bij
het initialiseren van een lege database. Alleen `.env`
wijzigen verandert geen gebruikersnaam of wachtwoord in
een bestaande database.

## Publiek containerimage

Het applicatie-image is publiek beschikbaar op GitHub
Container Registry:

```text
ghcr.io/jornevw/storingsmelder:1.1
```

Ophalen kan zonder aanmelden:

```powershell
docker pull ghcr.io/jornevw/storingsmelder:1.1
```

Versie `1.0` is eveneens gepubliceerd. We gebruiken
expliciete versienummers in plaats van `latest`.

De Compose-configuratie bouwt de applicatie lokaal vanuit
de Dockerfile.

De huidige Kubernetes-configuratie gebruikt versie `1.0`
van het gepubliceerde containerimage.

## Kubernetes

De applicatie kan ook uitgevoerd worden binnen een
Kubernetes-cluster.

De Kubernetes-opstelling bestaat uit:

- Een Deployment voor de Storingsmelder met twee replica's.
- Een Deployment voor PostgreSQL 18 met één replica.
- Een ClusterIP Service voor de Storingsmelder.
- Een ClusterIP Service voor PostgreSQL.
- Een ConfigMap voor niet-gevoelige configuratie.
- Een Secret voor het databasewachtwoord.
- Een PersistentVolumeClaim voor databaseopslag.

### 1. Kubernetes-omgeving voorbereiden

Start Docker Desktop en schakel Kubernetes in.

Controleer de omgeving:

```powershell
kubectl config current-context
kubectl get nodes
kubectl get storageclass
```

De Kubernetes-node moet de status `Ready` hebben.
Er moet ook een standaard StorageClass beschikbaar zijn.

Stop eventueel de Docker Compose-containers om een
poortconflict op poort 8000 te vermijden:

```powershell
docker compose stop
```

### 2. ConfigMap

De niet-gevoelige configuratie wordt opgeslagen in
`k8s/configmap.yaml`.

De ConfigMap heet `app-config` en bevat:

| Variabele | Waarde |
|---|---|
| APP_TITEL | Storingsmelder Leuven |
| POSTGRES_USER | storingsmelder |
| POSTGRES_DB | storingen |
| POSTGRES_HOST | db |
| POSTGRES_PORT | 5432 |

De applicatie leest de ConfigMap uit via `envFrom`.

De database leest de benodigde waarden uit via
`configMapKeyRef`.

Hierdoor staat de niet-gevoelige configuratie niet meer
rechtstreeks in de Deployments.

### 3. Kubernetes Secret aanmaken

Het databasewachtwoord wordt opgeslagen in een
Kubernetes Secret genaamd `db-secret`.

Maak een kopie van het voorbeeldbestand:

```powershell
Copy-Item k8s/secret.example.yaml k8s/secret.yaml
notepad k8s/secret.yaml
```

Vul een eigen wachtwoord in bij `POSTGRES_PASSWORD`.

Gebruik voor dit labo een lang, uniek wachtwoord met
letters en cijfers.

Het Secret gebruikt `stringData`, waardoor het wachtwoord
lokaal in leesbare tekst ingevoerd kan worden. Kubernetes
zet deze waarde om naar Base64.

Het echte bestand `k8s/secret.yaml` wordt niet opgenomen
in Git. Het voorbeeldbestand `k8s/secret.example.yaml`
bevat alleen de sleutel met een lege waarde.

Controleer of Git het echte Secret negeert:

```powershell
git check-ignore -v k8s/secret.yaml
git ls-files k8s/secret.yaml
```

Het laatste commando mag geen output geven.

### 4. Kubernetes-manifests toepassen

Voer de volgende commando's uit:

```powershell
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/db-pvc.yaml
kubectl apply -f k8s/db-service.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/db-deployment.yaml
kubectl rollout status deployment/db
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/storingsmelder
```

De bestanden worden afzonderlijk toegepast omdat
`secret.example.yaml` en `secret.yaml` hetzelfde
Kubernetes Secret definiëren.

Gebruik daarom niet zomaar `kubectl apply -f k8s/`.
Het voorbeeldbestand zou het echte Secret kunnen
overschrijven met een leeg wachtwoord.

### 5. Kubernetes-objecten controleren

```powershell
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get configmaps
kubectl get secrets
kubectl get pvc
kubectl get pv
```

De verwachte situatie is:

- Storingsmelder Deployment: 2/2 Ready.
- Database Deployment: 1/1 Ready.
- Alle applicatie-Pods: Running.
- ConfigMap app-config: aanwezig.
- Secret db-secret: aanwezig.
- PersistentVolumeClaim db-data: Bound.
- PersistentVolume: Bound.

### 6. Applicatie openen

Start een port-forward naar de Storingsmelder Service:

```powershell
kubectl port-forward service/storingsmelder 8000:80
```

Laat dit PowerShell-venster openstaan.

Open de applicatie op:

http://localhost:8000

Controleer in een tweede PowerShell-venster het
health-endpoint:

```powershell
curl.exe http://localhost:8000/health
```

Verwachte output:

```json
{"opslag":"PostgreSQL","status":"ok"}
```

### 7. Werking van de Kubernetes Services

De Storingsmelder Service gebruikt het type ClusterIP
en luistert op poort 80.

Het verkeer wordt doorgestuurd naar poort 8000 van
de applicatiecontainers.

De database Service gebruikt eveneens ClusterIP en
luistert op poort 5432.

De applicatie bereikt de database via de interne
DNS-naam `db`.

De database is niet rechtstreeks bereikbaar van
buiten het Kubernetes-cluster.

## Motivatie ConfigMaps en Secrets

De `DATABASE_URL` wordt samengesteld uit afzonderlijke
environment variables.

De niet-gevoelige instellingen komen uit de ConfigMap
en het wachtwoord komt uit het Secret.

De Deployments lezen het wachtwoord uit via
`secretKeyRef`.

De verbindings-URL wordt in de applicatie-Deployment
als volgt samengesteld:

```yaml
- name: DATABASE_URL
  value: "postgresql://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@$(POSTGRES_HOST):$(POSTGRES_PORT)/$(POSTGRES_DB)"
```

Hierdoor vermijden we dubbele configuratie en staan er
geen wachtwoorden rechtstreeks in de Deployments.

Hetzelfde manifest kan gebruikt worden in verschillende
omgevingen, zonder dat het containerimage opnieuw
gebouwd moet worden.

Base64 is geen encryptie. Iedereen die de gecodeerde
waarde kan lezen, kan deze zonder sleutel decoderen.

Daarom wordt `k8s/secret.yaml` uitgesloten via
`.gitignore`.

Het oorspronkelijke hardcoded databasewachtwoord
werd vervangen omdat dit al in de Git-geschiedenis stond.

### Configuratie wijzigen

Wanneer een ConfigMap of Secret gewijzigd wordt,
worden bestaande Pods niet automatisch herstart.

Voor wijzigingen aan environment variables van de
Storingsmelder:

```powershell
kubectl apply -f k8s/configmap.yaml
kubectl rollout restart deployment/storingsmelder
kubectl rollout status deployment/storingsmelder
```

Let op: het wijzigen van `POSTGRES_PASSWORD` in een
Secret verandert niet automatisch het wachtwoord
van een gebruiker in een bestaande PostgreSQL-database.

Bij een bestaande database moet het wachtwoord ook
in PostgreSQL zelf gewijzigd worden.

## Persistente opslag in Kubernetes

### PersistentVolumeClaim

PostgreSQL 18 gebruikt een PersistentVolumeClaim
genaamd `db-data`.

Deze wordt gedefinieerd in `k8s/db-pvc.yaml`.

De configuratie is:

| Instelling | Waarde |
|---|---|
| Naam | db-data |
| Capaciteit | 1 GiB |
| Access Mode | ReadWriteOnce |
| StorageClass | standard |
| ReclaimPolicy | Delete |
| VolumeBindingMode | WaitForFirstConsumer |

De StorageClass wordt automatisch gekozen omdat
`standard` de standaard StorageClass van het gebruikte
Kubernetes-cluster is.

Kubernetes maakt automatisch een PersistentVolume aan
wanneer een Pod de PVC gebruikt.

ReadWriteOnce betekent dat het volume door één node
tegelijk in read-write modus gebruikt kan worden.
Dit betekent niet dat slechts één Pod toegang heeft.

### PostgreSQL 18 opslagpad

De PVC wordt in de PostgreSQL-container gemount op:

```text
/var/lib/postgresql
```

PostgreSQL 18 bewaart zijn databasebestanden intern in:

```text
/var/lib/postgresql/18/docker
```

Dit verschilt van oudere PostgreSQL-versies, waarbij
`/var/lib/postgresql/data` gebruikt werd als standaard
mountpoint.

### Deployment-strategie

De database gebruikt de Recreate-strategie:

```yaml
strategy:
  type: Recreate
```

Bij een rollout wordt hierdoor de oude database-Pod
gestopt voordat de nieuwe database-Pod gestart wordt.

Dit voorkomt dat tijdens een normale rollout twee
PostgreSQL-instanties tegelijk dezelfde databasebestanden
gebruiken.

De Storingsmelder behoudt de standaard RollingUpdate-
strategie.

### Opslag controleren

```powershell
kubectl get storageclass
kubectl get pvc
kubectl get pv
kubectl describe pvc db-data
```

Het interne PostgreSQL-opslagpad controleren:

```powershell
kubectl exec deployment/db -- printenv PGDATA
```

De Deployment-strategie controleren:

```powershell
kubectl get deployment db -o jsonpath="{.spec.strategy.type}"
```

## Persistente opslag testen

### Test 1: Zonder PersistentVolumeClaim

Zonder een PVC worden de databasegegevens opgeslagen
in de tijdelijke opslag van de container.

Bij het verwijderen van de database-Pod gaan de
opgeslagen gegevens verloren.

Kubernetes maakt automatisch een nieuwe Pod aan,
maar herstelt de oorspronkelijke databasegegevens niet.

### Test 2: Met PersistentVolumeClaim

Maak twee storingsmeldingen aan via de webapplicatie.

Verwijder vervolgens de database-Pod:

```powershell
kubectl get pods -l app=db
kubectl delete pod -l app=db
kubectl get pods -l app=db -w
```

Kubernetes maakt automatisch een nieuwe database-Pod aan.

De nieuwe Pod gebruikt dezelfde PersistentVolumeClaim
en hetzelfde PersistentVolume.

Wanneer PostgreSQL opnieuw beschikbaar is, horen de
oorspronkelijke storingsmeldingen nog aanwezig te zijn.

Controleer de opslag:

```powershell
kubectl get pvc
kubectl get pv
```

### Test 3: Volledige omgeving inclusief PVC verwijderen

Let op: deze test verwijdert ook de opgeslagen
databasegegevens.

Stop eerst de port-forward.

```powershell
kubectl delete -f k8s/deployment.yaml -f k8s/service.yaml
kubectl delete -f k8s/db-deployment.yaml -f k8s/db-service.yaml
kubectl delete -f k8s/db-pvc.yaml
kubectl delete -f k8s/configmap.yaml -f k8s/secret.yaml
```

Controleer of de opslag verwijderd is:

```powershell
kubectl get pvc
kubectl get pv
```

Wanneer de PVC verwijderd wordt, wordt het bijbehorende
PersistentVolume ook verwijderd omdat de StorageClass
de ReclaimPolicy `Delete` gebruikt.

Bouw de omgeving opnieuw op:

```powershell
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/db-pvc.yaml
kubectl apply -f k8s/db-service.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/db-deployment.yaml
kubectl rollout status deployment/db
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/storingsmelder
```

Kubernetes maakt een nieuwe PVC en een nieuw
PersistentVolume aan.

De oorspronkelijke storingsmeldingen horen niet meer
aanwezig te zijn.

### Overzicht opslaggedrag

| Actie | Gegevens behouden |
|---|---|
| Database-Pod verwijderen zonder PVC | Nee |
| Database-Pod verwijderen met PVC | Ja |
| Database-Deployment opnieuw uitrollen met PVC | Ja |
| Deployment verwijderen met behoud van PVC | Ja |
| PVC verwijderen met ReclaimPolicy Delete | Nee |

Persistente opslag is geen backup. Het zorgt ervoor
dat gegevens het vervangen van een Pod overleven,
maar beschermt niet tegen het verwijderen van de
opslag zelf.

## Kubernetes stoppen zonder dataverlies

Stop eerst de actieve port-forward met Ctrl+C.

Schaal de applicatie en database naar nul replica's:

```powershell
kubectl scale deployment/storingsmelder --replicas=0
kubectl scale deployment/db --replicas=0
```

De PVC en het PersistentVolume blijven behouden.

Opnieuw starten:

```powershell
kubectl scale deployment/db --replicas=1
kubectl rollout status deployment/db
kubectl scale deployment/storingsmelder --replicas=2
kubectl rollout status deployment/storingsmelder
```

Start daarna opnieuw de port-forward:

```powershell
kubectl port-forward service/storingsmelder 8000:80
```

## Troubleshooting

### Kubernetes-context ontbreekt

```powershell
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl get nodes
```

Controleer of Kubernetes ingeschakeld is in Docker Desktop.

### CreateContainerConfigError

Controleer of de benodigde ConfigMap en het Secret
bestaan en of de sleutels correct geschreven zijn.

```powershell
kubectl get configmaps
kubectl get secrets
kubectl describe pod -l app=storingsmelder
kubectl describe pod -l app=db
```

### CrashLoopBackOff

Bekijk de logs van de applicatie en de database:

```powershell
kubectl logs -l app=storingsmelder --tail=80 --prefix
kubectl logs deployment/db --tail=50
```

De applicatie kan tijdens het opstarten tijdelijk
problemen ondervinden wanneer PostgreSQL nog niet
beschikbaar is.

### PVC blijft op Pending

```powershell
kubectl describe pvc db-data
kubectl get storageclass
```

Bij WaitForFirstConsumer wordt het PersistentVolume
pas aangemaakt wanneer een Pod de PVC gebruikt.

### Port-forward werkt niet

Controleer eerst of de applicatie-Pods draaien:

```powershell
kubectl get pods
kubectl logs -l app=storingsmelder --tail=50
```

Start vervolgens de port-forward opnieuw:

```powershell
kubectl port-forward service/storingsmelder 8000:80
```

Controleer ook of Docker Compose niet gelijktijdig
poort 8000 gebruikt.

### Secret wordt toch gevolgd door Git

Wanneer een bestand al door Git gevolgd wordt,
is alleen het toevoegen aan `.gitignore` onvoldoende.

Verwijder het bestand uit de Git-index:

```powershell
git rm --cached k8s/secret.yaml
```

Het lokale bestand blijft hierbij behouden.

Wanneer het wachtwoord eerder gecommit werd, moet
het ook vervangen worden.

## Bestanden in de repository

- `Dockerfile`: bouwt het applicatie-image.
- `compose.yaml`: start de applicatie en PostgreSQL samen.
- `.dockerignore`: sluit onder andere `.env`, Git-bestanden
  en lokale data uit van de build.
- `.gitignore`: sluit onder andere `.env`, het echte
  Kubernetes Secret en lokale archiefbestanden uit.
- `.env.example`: toont welke lokale instellingen nodig zijn.
- `app.py`: broncode van de applicatie.
- `requirements.txt`: Python-afhankelijkheden.
- `templates/`: HTML-templates van de applicatie.
- `k8s/configmap.yaml`: niet-gevoelige configuratie.
- `k8s/deployment.yaml`: Storingsmelder Deployment.
- `k8s/service.yaml`: Storingsmelder Service.
- `k8s/db-deployment.yaml`: PostgreSQL Deployment.
- `k8s/db-service.yaml`: PostgreSQL Service.
- `k8s/db-pvc.yaml`: PersistentVolumeClaim.
- `k8s/secret.example.yaml`: voorbeeld van het Secret.
- `oefening/`: Whoami-oefening met een ConfigMap.
- `bewijs/LW6/`: bewijsmateriaal van lesweek 6,
  indien opgenomen in Git.

## Lokale bestanden

De volgende bestanden worden niet opgenomen in Git:

- `.env`
- `k8s/secret.yaml`
- `archief/`

Deze bestanden bevatten lokale instellingen,
wachtwoorden of lokale archiefgegevens.

## Auteur

Jorne Van Wyngene

Graduaat Systeem- en Netwerkbeheer

Cloud computing