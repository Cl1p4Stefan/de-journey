# PLAN.md: QA → Data Engineering în 12 săptămâni

Sursa de adevăr pentru parcursul meu. Orice schimbare se face aici, cu motivul scris.

## Profil
- QA manual 4 ani + automation 1 an. Python/SQL/Git: începător.
- ~20 h/săptămână (~3-4 h/zi, 5 zile + o sesiune mai scurtă de recapitulare).
- Windows. Poziționare: **Data Engineer cu focus pe data quality**.

## Obiectiv final
1. Proiect cap-coadă: ingestie Python → raw layer → warehouse → dbt → teste de calitate → Airflow → dashboard, în Docker, cu CI în GitHub Actions.
2. 5+ aplicări la joburi.

## Decizii de stack (de ce)
- **Warehouse: PostgreSQL în Docker.** Gratuit, apare în multe joburi, același SQL se mută ușor în alte warehouse-uri.
- **Transformări: dbt (dbt-postgres).** Standard în industrie; testele lui sunt ca testele automate pe care le știi deja.
- **Orchestrare: Airflow** (în Docker).
- **Dashboard: Metabase** (în Docker). Rapid de pus în picioare, nu te scoate din focusul pe data engineering.
- **Teste Python: pytest.**
- Versiunile se verifică la începutul fiecărei săptămâni care introduce o unealtă nouă.

## Reguli săptămânale
- O idee nouă pe rând. Fiecare săptămână are livrabile cu criteriu „gata".
- Comanda „Final de săptămână" înainte de a trece mai departe. Dacă livrabilele nu sunt gata, repetăm sau ajustăm planul.
- Tot ce construiesc ajunge în repo-ul `de-journey`, cu commit-uri clare.
- Linia roșie: data quality. În fiecare săptămână fac cel puțin un lucru care arată avantajul meu de QA.

## Structura repo-ului
```
de-journey/
├── PLAN.md
├── PROGRESS.md
├── .gitignore
├── day01/ ... (exerciții zilnice)
├── week02/ ... (exerciții pe săptămâni)
└── project/ (proiectul cap-coadă, din săptămâna 6)
```

---

## Faza 1: Fundații (săptămânile 1-4)

### Săptămâna 1: Setup, Git, bazele Python
- Setup verificat (Python, VS Code, Git, GitHub, `.venv`), `.gitignore`, primul commit/push.
- Python: variabile, tipuri, `if`, `for`/`while`.
- **Livrabile:** `day01/order.py` (total comandă cu f-string + `INVALID ORDER` dacă `quantity <= 0`); minim 5 commit-uri cu mesaje clare.
- **Gata când:** repo-ul pe GitHub arată fără `.venv`, iar scripturile rulează cu `python fișier.py`.
- **Data quality:** primul check de validare (cantitate invalidă).

### Săptămâna 2: Python pentru date
- Funcții, `list`, `dict`, citire/scriere CSV și JSON, `try/except`, intro în `pytest`.
- **Livrabile:** script care citește un `orders.csv` realist (cu rânduri murdare), validează fiecare rând și scrie rândurile bune în `clean_orders.csv` și cele rele în `rejected_orders.csv`, plus 5 teste `pytest` pentru funcțiile de validare.
- **Gata când:** testele trec și fiecare rând respins are un motiv scris.
- **Data quality:** validatori testați (null, tip greșit, valori negative, duplicate).

### Săptămâna 3: SQL I
- PostgreSQL local (Docker sau instalare simplă), `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, agregări, `GROUP BY`, `HAVING`.
- **Livrabile:** schema `customers`/`orders`/`order_items` populată cu date realiste; 15 interogări rezolvate, salvate în `week03/queries.sql`.
- **Gata când:** pot explica fiecare interogare fără să mă uit la soluție.
- **Data quality:** interogări care găsesc duplicate, NULL-uri neașteptate, totaluri care nu se potrivesc.

### Săptămâna 4: SQL II
- `JOIN` (inner/left), subinterogări, CTE-uri, window functions (`ROW_NUMBER`, `SUM() OVER`, `LAG`).
- **Livrabile:** 15 interogări avansate (top clienți pe lună, deduplicare cu `ROW_NUMBER`, retenție simplă); un fișier `week04/dq_checks.sql` cu minim 8 verificări de calitate.
- **Gata când:** rezolv o problemă nouă cu JOIN + CTE în ~20 min.
- **Checkpoint 1:** dacă SQL-ul nu e solid, săptămâna 5 devine repetiție + practică, iar planul se mută cu o săptămână.

---

## Faza 2: Ingestie și modelare (săptămânile 5-7)

### Săptămâna 5: Ingestie cu Python
- `requests` către un API public, `pandas` de bază, încărcare în Postgres (SQLAlchemy sau psycopg), logging.
- Idempotență (analogie: test repetabil): rulezi scriptul de două ori și nu apar duplicate.
- **Livrabile:** script care aduce date dintr-un API, le salvează brute în Postgres și poate fi rulat de mai multe ori fără efecte duble.
- **Gata când:** după 2 rulări consecutive, numărul de rânduri e același.

### Săptămâna 6: Modelare de date și alegerea proiectului
- Straturi `raw` → `staging` → `marts`, fact/dimension, star schema.
- Aleg dataset-ul și întrebările de business ale proiectului.
- **Livrabile:** `project/README.md` cu: sursa de date, diagrama straturilor, 5 întrebări de business, lista de reguli de data quality planificate.
- **Gata când:** pot explica proiectul în 2 minute, fără să citesc.

### Săptămâna 7: Docker și raw layer
- Docker și `docker compose`, Postgres în container, structura proiectului.
- **Livrabile:** `docker compose up` pornește Postgres, iar ingestia din Python umple schema `raw` cu datele reale ale proiectului.
- **Gata când:** un repo clonat de la zero pornește cu 2-3 comenzi documentate în README.
- **Checkpoint 2:** dacă Docker sau ingestia nu merg stabil, completez înainte de dbt.

---

## Faza 3: Transformare și calitate (săptămânile 8-9)

### Săptămâna 8: dbt I
- Instalare dbt, `sources`, modele `staging`, `ref()`, teste generice (`not_null`, `unique`, `accepted_values`, `relationships`).
- **Livrabile:** modele staging pentru toate sursele și teste dbt pe cheile principale.
- **Gata când:** `dbt run` și `dbt test` rulează curat, iar un test pică intenționat când stric datele.

### Săptămâna 9: dbt II și data quality
- Modele `marts` (fact + dimensiuni), `dbt docs`, teste singulare (SQL custom), freshness, modele incrementale (intro).
- **Livrabile:** marts care răspund la cele 5 întrebări de business; minim 15 teste de calitate documentate; raport/tabel cu rândurile respinse.
- **Gata când:** pot demonstra un bug injectat în date care este prins de teste.
- **Portofoliu:** „Data quality report" în README, cu exemple de bug-uri prinse.

---

## Faza 4: Orchestrare, CI, dashboard, joburi (săptămânile 10-12)

### Săptămâna 10: Airflow
- Concepte: DAG, task, schedule, retry, dependențe. Airflow în Docker.
- **Livrabile:** un DAG care rulează ingestia, apoi `dbt run`, apoi `dbt test`.
- **Gata când:** DAG-ul rulează cap-coadă din UI și eșuează vizibil dacă un test dbt pică.
- **Începe aplicările:** CV și LinkedIn actualizate (vezi săptămâna 12), primele 2 aplicări.

### Săptămâna 11: CI și dashboard
- GitHub Actions: lint (`ruff`), `pytest`, `dbt` build pe un Postgres de test.
- Metabase conectat la marts, 3-4 grafice care răspund la întrebările de business.
- **Livrabile:** workflow CI verde pe `main`; dashboard cu capturi în README.
- **Gata când:** un PR cu test stricat este blocat de CI.

### Săptămâna 12: Finisare, portofoliu, aplicări, interviuri
- README final: arhitectură (diagramă), cum se rulează, decizii luate, secțiunea de data quality.
- CV și LinkedIn: poziționare „Data Engineer cu background de QA".
- Minim 5 aplicări totale; 2-3 simulări de interviu (SQL, Python, design de pipeline).
- **Gata când:** un recruiter poate înțelege proiectul din README în 3 minute.

---

## Interviu: teme de pregătit (din săptămâna 8)
SQL (JOIN, window functions, deduplicare), Python (structuri de date, funcții, erori), design de pipeline (idempotență, backfill, ce faci când datele sosesc greșit, cum măsori calitatea).

## Cum țin evidența
La fiecare „Final de săptămână" adaug în `PROGRESS.md`: ce am livrat, ce a fost greu, ce repet, ce urmează.
