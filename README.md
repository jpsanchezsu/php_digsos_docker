# PHP i MySQL amb Docker — DIGISOS

Pràctiques del mòdul **DIGISOS** (1r DAM, Institut Pedralbes) on aprenc a executar **PHP al servidor**, a generar HTML dinàmicament i a connectar PHP amb una base de dades **MySQL**, tot dins de contenidors **Docker**.

**Autor:** Juan Pablo Sánchez Suárez

---

## Activitats

| Activitat | Fitxers | Què fa |
|---|---|---|
| **Catàleg de productes amb PHP** | `src/products.php` | Mostra un catàleg de productes guardats en un array PHP, els classifica per preu amb una funció i permet filtrar-los per categoria amb paràmetres GET. |
| **AEA3.4 — La meva col·lecció de videojocs** | `src/index.php`, `src/form.php`, `src/process.php`, `src/db.php`, `src/header.php`, `src/footer.php`, `db/init.sql` | Aplicació que guarda videojocs en una base de dades MySQL. Un formulari envia les dades per POST, PHP les valida i les insereix amb PDO, i la pàgina principal les recupera amb un SELECT. |

---

## Estructura del projecte

```
php_digsos_docker/
├── docker-compose.yml   # Serveis: web (PHP + Apache), db (MySQL) i adminer
├── Dockerfile           # Imatge PHP amb l'extensió pdo_mysql
├── db/
│   └── init.sql         # Crea la taula games la primera vegada
└── src/                 # Codi de l'aplicació (es munta a /var/www/html)
    ├── db.php           # Connexió amb MySQL mitjançant PDO
    ├── header.php       # Capçalera, menú i estils compartits
    ├── footer.php       # Peu de pàgina compartit
    ├── index.php        # Llistat de videojocs (SELECT)
    ├── form.php         # Formulari per afegir un videojoc
    ├── process.php      # Rep les dades per POST, les valida i fa l'INSERT
    └── products.php     # Catàleg de productes (activitat anterior)
```

---

## Com executar-lo

Cal tenir **Docker** i **Docker Compose** instal·lats.

```bash
git clone https://github.com/jpsanchezsu/php_digsos_docker.git
cd php_digsos_docker
docker compose up -d --build
```

Quan els contenidors estiguin en marxa:

| URL | Què hi ha |
|---|---|
| http://localhost:8080 | La col·lecció de videojocs |
| http://localhost:8080/form.php | Formulari per afegir un videojoc |
| http://localhost:8080/products.php | Catàleg de productes |
| http://localhost:8081 | Adminer (servidor `db`, usuari `appuser`, contrasenya `apppass`, base de dades `videojocs`) |

La primera vegada MySQL triga uns segons a arrencar.

Per aturar-ho sense perdre les dades:

```bash
docker compose down
```

> `docker compose down -v` també esborra el volum `mysql_data` i, amb ell, tots els videojocs guardats.

---

## Tecnologies

- PHP 8.3 amb Apache
- MySQL 8.4
- PDO amb consultes preparades (`prepare()` i `execute()`)
- Docker i Docker Compose (bind mount per al codi i named volume per a les dades)
- Adminer
- HTML i CSS

---

## Conceptes treballats

- PHP s'executa al servidor: el navegador només rep l'HTML resultant.
- Arrays, funcions, condicionals i bucles `foreach` en PHP.
- Paràmetres **GET** (`$_GET`) per filtrar i formularis **POST** (`$_POST`) per enviar dades.
- Validació de les dades al servidor.
- Consultes SQL `SELECT` i `INSERT` des de PHP.
- Reutilització de codi amb `require` i `include`.
- Persistència de dades amb un volum de Docker.

> Les contrasenyes del `docker-compose.yml` són d'exemple, per treballar en local. En un projecte real no es guardarien al repositori.
