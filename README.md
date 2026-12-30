# opt-ci-cd

Primera implementació de CI/CD amb GitHub i GitHub Actions, sobre un projecte web senzill.

https://kronna1.github.io/opt-ci-cd/

![CI](https://github.com/kronna1/opt-ci-cd/actions/workflows/ci-cd.yml/badge.svg)

## Què és CI / CD ?

* **CI** ***(Continuous Integration)*** - Integració contínua, comprovar automàticament que el codi compila mitjançant *[linters](https://keepcoding.io/blog/que-es-un-linter-en-programacion/)*, (programes que analitzen les línies de codi i en detecten possibles errors) i tests (realitzats mitjançant GitHub Actions).

* **CD** ***(Continuous Deployment)*** - Si totes les proves es superen sense errors, el codi es "desplega" (utilitza, aplica, mostra) automàticament a l'entorn receptor sense necessitat de realitzar passos manuals, (en aquest cas, publicar la pàgina web mitjançant un *GitHub Pages*).

## Què és necessari per realitzar aquesta pràctica de CI / CD?

* Un compte a la plataforma de hosting de repositoris GitHub
* L'eina VCS *(Version Control System)* Git instal·lada al nostre ordinador
* Un editor de codi / IDE *(Integrated Development Enviroment)*, com Visual Studio Code
* Coneixements bàsics sobre Git, HTML / CSS i JavaScript
* Descarregar i instal·lar [NodeJS](https://nodejs.org/en/download)

## L'estructura de carpetes

Per realitzar aquest projecte s'ha seguit la següent esctructura de carpetes:

    ci-cd-web/
    ├─ src/ (fitxers web)
    │  ├─ index.html
    │  ├─ styles.css 
    │  └─ app.js ()
    ├─ tests/
    │  └─ app.test.js
    ├─ package.json
    ├─ package-lock.json   (generat automàticament en NodeJS = npm)
    ├─ .gitignore (conté fitxers que no cal afegir al repositori, generats automaticament per NodeJS / tests)
    └─ .github/
    └─ workflows/
        └─ ci-cd.yml   (fitxer de configuració del workflow de GitHub Actions)

> Durant el projecte es crearan **2 directoris més** : **node_modules** (creat automàticament per NodeJS) i **dist/** (generat en els tests). NO inclourem aquests, els afegirem al fitxer .gitignore **ABANS** de realitzar el primer *git add*

## 1. Creació del directori local

Per iniciar qualsevol projecte de desenvolupament, el recomanable és crear un directori / carpeta que contingui tots els recursos necessaris: codi, fitxers, etc.

Podem crear-la des del terminal amb: ***mkdir ci-cd-web && cd ci-cd-web***

Un cop dins, inicialitzem Git, per mantenir un control de versions dels fitxers que contingui el directori:

> **IMPORTANT:** El codi a provar ha de residir a la branca *main*, ja que GitHub Workflow només pot treballar sobre aquesta

## 2. Creació dels fitxers

Un cop creat l'arbre de directoris base, crearem els fitxers i els dotarem de contingut:

### /src/index.html

    <!doctype html>
    <html lang="ca">
    <head>
        <meta charset="utf-8" />
        <title>CI/CD Demo</title>
        <link rel="stylesheet" href="./styles.css" />
    </head>
    <body>
        <h1 id="title">Hola CI/CD 👋</h1>
        <script type="module" src="./app.js"></script>
    </body>
    </html>

### src/styles.css

    body { font-family: system-ui, sans-serif; max-width: 60ch; margin: 4rem auto; }

### src/app.js

    export function greet(name) {
    return `Hola ${name}`;
    }
    console.log(greet("ASIX"));

### tests/app.test.js

    import { greet } from "../src/app.js";

    test("greet retorna el nom", () => {
    expect(greet("Món")).toBe("Hola Món");
    });

### package.json

Es crea automàticament en executar la comanda ***npm init -y*** (primer cal instal·lar [NodeJS](https://nodejs.org/en/download))

![alt text](images\images\image-1.png)

Un cop creat, n'editarem el seu contingut al nostre IDE, ha de quedar així:

    {
        "name": "ci-cd-web",
        "version": "1.0.0",
        "type": "module",
        "scripts": {
            "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js --runInBand",
            "build": "cp -r src dist"
        },
        "devDependencies": {
            "jest": "^30.0.0"
        }
    }

* "type": "module" permeten fer servir import/export a app.js i als tests.

* npm test executa els tests. Jest necessita --experimental-vm-modules per entendre import; si poses només jest, falla : *Cannot use import statement outside a module*.

* npm run build copia src/ a dist/ (llest per desplegar a Pages).

* NO canviem devDependencies: deixem la versió de Jest que hi ha posat npm install. Si no coincideix amb la del package-lock.json, el pas npm ci del pipeline fallarà

#### Comprovem que funciona localment

***npm test***
> Si no funciona, provem d'afegir l'extensió ".cmd"

![alt text](images\images\image-2.png)
> Hem d'afegir .cmd al darrera de la comanda perquè npm correspon a 3 comandes equivalents (1 per a PowerShell ".ps1" l'altra per al cmd ".cmd" i una última, sense extensió corresponent al shell de UNIX i Git Bash)

> En Windows sol "saltar" directament a l'opció per a PowerShell, però normalment l'execució d'scripts en aquest està restringida, *inclús en permisos d'Administrador*
---
---
> Si es desitja utilitzar PowerShell es pot executar alguna de les comandes següents:

* ***Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass*** - Només vàlid per a la finestra actual

* ***Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned*** - La solució definitiva (canvia la política d'execució d'scripts per a l'usuari actual)

* ***powershell -ExecutionPolicy Bypass -File .\script.ps1*** - Permet executar un script concret sense realitzar canvis.

---
---

***npm run build***

![alt text](images\images\image-3.png)
> Si treballem des d'un equip Windows, aquesta comanda fallarà, ja que intenta realitzar l'operació *cp*, però aquesta no existeix per aquest SO.

> Si això succeeix, PERÒ EL PAS ANTERIOR HA RESULTAT **EXITÓS**, NO realitzem aquesta prova en local, es comprovarà remotament mitjançant GitHub Actions que tot funciona correctament.
---
---

### .gitignore

Aquest fitxer inclou tot allò que NO s'ha de guardar en el repositori local ni remot, ja que són fitxers creats automàticament pels processos de validació ( /dist ) o pel mateix Node.js ( node_modules/ ), (l'entorn d'execució que fem servir per instal·lar les dependències, executar els tests amb Jest i generar el build del projecte).

El creem des del *cmd* amb: ***(echo node_modules/ & echo dist/) > .gitignore***
![alt text](images\images\image-4.png)

> Amb aquesta comanda creem el fitxer i alhora indiquem quins fitxers NO es guardaran al repositori.

### .github\workflows

Des del cmd, crearem el nou directori *.github\workflows*

![alt text](images\images\image-5.png)

Un cop fet, des de l'editor de codi afegirem un fitxer d'extensió *.yml* per configurar l'ús que en farem de GitHub Actions. El seu contingut serà el següent:

    name: CI & CD

    on:
    push:
        branches: [ "main" ]
    pull_request:
        branches: [ "main" ]

    permissions:
    contents: read
    pages: write       # necessari per desplegar a GitHub Pages
    id-token: write    # necessari per a la publicació OIDC

    jobs:
    ci:
        runs-on: ubuntu-latest
        steps:
        - name: Checkout codi
            uses: actions/checkout@v7

        - name: Node.js
            uses: actions/setup-node@v7
            with:
            node-version: "24"

        - name: Instal·lar dependències
            run: npm ci

        - name: Executar tests
            run: npm test

        - name: Build
            run: npm run build

        - name: Carregar artefacte per a Pages
            uses: actions/upload-pages-artifact@v5
            with:
            path: "dist"

    deploy:
        needs: ci
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        runs-on: ubuntu-latest
        environment:
        name: production
        url: ${{ steps.deploy.outputs.page_url }}
        steps:
        - name: Configurar Pages
            uses: actions/configure-pages@v6

        - name: Desplegar a Pages
            id: deploy
            uses: actions/deploy-pages@v5

## 3. Realització del primer commit

Un cop creats tots els fitxers, realitzarem el primer commit:

***git init -b main***
> Pujarem els continguts bàsics a la branca *main* directament per evitar que GitHub Actions no pugui realitzar les comprovacions

![alt text](images\images\image-12.png)

***git add .***
> Afegim tot el contingut del directori al repositori Git

![alt text](images\images\image-11.png)

> Abans podem assegurar-nos sobre en quina branca s'afegirà el commit : ***git branch --show-current***
![alt text](images\images\image-9.png)

> I comprovar l'estat del repositori Git: ***git status***

![alt text](images\images\image-10.png)

***git commit -m "Inicial: web + tests"***
> Realitzem el primer commit

![alt text](images\images\image-8.png)
> **És important que NO realitzem el commit ABANS de crear i afegir els fitxers desitjats a *.gitignore***

***git remote add origin https://github.com/EL_TEU_USUARI/nom-del-repositori-remot.git***

> Afegim el repositori remot (GitHub)

![alt text](images\images\image-7.png)

***git push -u origin main***
> Finalment, pugem el contingut del repositori local (Git) al remot (GitHub) **havent prèviament creat el repositori remot a la pàgina web de GitHub**

> Si el repositori remot conté algun fitxer que **NO** estigui present al repositori local, es produirà un error per conflicte de versions.

![alt text](images\images\image-6.png)

Per solucionar-ho, primer es va provar a realitzar git pull, (per aconseguir els fitxers del remot al local), però **NO** va funcionar:
![alt text](images\images\image-13.png)

![alt text](images\images\image-14.png)
> El conflicte que impedia la realització de *push* NO eren els fitxers faltants, sinó que, com el repositori remot NO estava buit, perquè s'havia creat el fitxer *README.md* directament al remot, ambdós repositoris partien d'una història diferent, i no es podien *"unir"* sense indicar com fer-ho.

Per solucionar-ho, es va utilitzar la comanda ***git pull origin main --allow-unrelated-histories --no-rebase***
![alt text](images\images\image-15.png)
> En aquesta s'indica que es permet la unió dels 2 repositoris, encara que tinguin una història diferent (*--allow-unrelated-histories*) i que no es sobreescrigui els fitxers anteriors del remot (--no-rebase).

    Un matís sobre l'anterior: quan realitzem un git pull, realment estem realitzant 2 operacions:

    1) git fetch --> Baixa els commits nous del remot al local

    2) Integra els fitxers del remot amb el repositori local

    Per fer aquest 2n pas, té 2 opcions:

    2.1) merge --> Uneix les 2 puntes de la història en un punt comú (les fusiona)

    2.2) rebase --> Reescriu els commits del remot, eliminant els originals i afegint-ne una còpia després dels fitxers pujats del local


    *Quina opció s'aplica per defecte? Depèn de la configuració de l'usuari. 

    *Amb --no-rebase garantim que es realitza merge, independenment de la configuració base

|Esquema *Merge*             | Esquema *Rebase*            |
|:--------------------------:|:---------------------------:|
|![alt text](images\images\image-16.png)   | ![alt text](images\images\image-17.png)   |

## 4. Creació del site amb GitHub Pages

Un cop pujats tots els continguts al repositori remot de GitHub, podem hostejar una pàgina web dins de la mateixa plataforma.

Per fer-ho, accedim a la configuració del repositori:

![alt text](images\images\image-19.png) --> ![alt text](images\images\image-18.png) --> ![alt text](images\images\image-22.png) --> ![alt text](images\images\image-21.png)

![alt text](images\images\image-57.png)

https://kronna1.github.io/opt-ci-cd/

## 5. GitHub Actions

Un cop activat el site, podem accedir a la pestanya de GitHub Actions i veure el progrés de les tasques de prova i desplegament:

![alt text](images\images\image-19.png) --> ![alt text](images\images\image-23.png) --> ![alt text](images\images\image-24.png)

> Si desitgem tornar a realitzar les proves manualment podem fer-ho amb el botó ***Re-run all jobs***

![alt text](images\images\image-25.png)

> Addicionalment també podem consultar l'històric de proves realitzades accedint a:

![alt text](images\images\image-26.png)

> Com podem veure, el primer intent va resultar fallit, perquè per al moment en que s'havia pujat tot el codi a GitHub, encara no s'havia activat el site, pel que el deployment va ser impossible.

En el segon intent (amb el site ja activat), les proves i el desplegament van sorgir sense errors.

## 6. Implementació de CI/CD per al flux de treball

Per posar-ho en pràctica, un cop desplegat aquest entorn de proves implementat en el nostre repositori, realitzarem alguns petits canvis per practicar el que és un flux de treball recomanable en GitHub:

### 0. Punt de partida net

> Abans de començar ens assegurarem de comptar amb els mateixos arxius al repositori local que al remot.

Per fer ho:

Canviem a la branca de treball (en el nostre cas *main*)

![alt text](images\images\image-28.png)

I comprovem que el repositori local està al dia

![alt text](images\images\image-29.png)

Per últim comprovem que no hi ha res que publicar *push* al repositori remot

![alt text](images\images\image-30.png)

### 1. Crear una branca per a cada tasca

> Per mantenir el repositori ordenat, és recomanable emprar diverses branques per organitzar els diferents fluxos de treball. Els habituals són:

* main (branca principal)
* dev (desenvolupament)
* feature (noves funcionalitats)*
* fix (solucions d'errors o *bugs*)*
* hotfix (solució d'errors urgents)*
* release (versions del software)*
* refactor (reestructuració de codi)*
* docs (documentació: guies, manuals, wikis...)*

*--> Aquests marcats *normalment* NO són branques de per si, sinò prefixos de branques més específiques, per exemple fix/login-error

![alt text](images\images\image-27.png)

Addicionalment, si volem protegir la branca *main*, podem afegir regles des de GitHub:

![alt text](images\images\image-31.png) --> ![alt text](images\images\image-32.png) --> ![alt text](images\images\image-33.png) --> ![alt text](images\images\image-34.png)

Anomenem la nova regla i l'activem:

![alt text](images\images\image-35.png) --> ![alt text](images\images\image-36.png)

Establim quines branques es veuran afectades:
![alt text](images\images\image-38.png)

![alt text](images\images\image-39.png)
> Nosaltres només volem restringir *main*

Podem establir-ho de 2 formes:

* Marcar la branca per defecte *Default*, que en aquest repositori és *main*

    ![alt text](images\images\image-40.png)
* Marcar la branca *main* explícitament

    ![alt text](images\images\image-41.png) --> ![alt text](images\images\image-43.png) --> ![alt text](images\images\image-44.png)

> En el nostre cas, ambdues opcions són equivalents

![alt text](images\images\image-45.png)

A continuació establirem a què obliga aquesta nova regla marcant caselles a la secció ***Rules***:

#### ☑ Require a pull request before merging

![alt text](images\images\image-46.png)

* Required approvals = 0 (per evitar bloquejos si GitHub NO permet aprovar el teu propi PR)

    ![alt text](images\images\image-47.png)

#### ☑ Require status checks to pass

![alt text](images\images\image-48.png)

* Indiquem quin *check* ha de superar
![alt text](images\images\image-49.png) 

    ![alt text](images\images\image-50.png)

    ![alt text](images\images\image-52.png)

Finalment, un cop configurada la regla, la creem :
![alt text](images\images\image-53.png)

I la posem a prova :

>Provem a publicar directament a *main*

![alt text](images\images\image-54.png)

> Fem un commit buit

![alt text](images\images\image-55.png)

> Provem a fer un *push*

![alt text](images\images\image-56.png)
> Falla, indicant-nos que el repositori remot l'ha rebutjat per no complir les normes (el canvis s'han de realitzar des d'un PR i han de superar el test *ci* )


### 2. Fer commits petits i clars

> Els projectes de desenvolupament poden créixer molt ràpidament. Per això, és recomanable que cada commit inclogui un conjunt reduït de canvis relacionats entre si i tingui un missatge descriptiu, breu i entenedor que expliqui el propòsit de forma clara.

Un exemple seria --> *fix: correct login validation*

---
Fem un canvi petit, una alteració al títol del site :

![alt text](images\images\image-58.png) --> ![alt text](images\images\image-59.png) --> ![alt text](images\images\image-60.png)

**ABANS**
![alt text](images\images\image-57.png)

**ARA**

Comprovem les diferències respecte a la versió anterior:

    git diff --> Mostra exactament la línia canviada
![alt text](images\images\image-62.png)
> Com podem veure, apareix index, indicant que se'n ha produït algun canvi (també es mostra README perquè s'està elaborant la documentació)

    git status
![alt text](images\images\image-63.png)

A continuació, canviarem de branca:

![alt text](images\images\image-64.png)

Realitzarem un commit al repositori local (incloent només el canvi a index.html):
![alt text](images\images\image-65.png)

### 3. Obrir un Pull Request (PR) cap a main

> Abans d'integrar els canvis directament sobre la branca principal, cal que se'n realitzin algunes comprovacions, pel que primer es realitzarà una PR per indicar quins canvis es volen integrar.

Un cop fet el commit al repositori local, publicarem els canvis al remot, a la branca *feat/canvia-titol*

![alt text](images\images\image-66.png)
> El *-u* enllaça la branca local amb la remota; els propers push d'aquesta branca poden ser només *git push*.

### 4. Deixar que CI s'executi sobre el PR

> Abans d'integrar els canvis directament sobre la branca principal, cal que se'n realitzin algunes comprovacions, com tenim creat el workflow CI/CD, podem delegar la verificació a GitHub Actions

Ara accedim a GitHub, des d'on a l'accedir al repositori se'ns mostrarà:

![alt text](images\images\image-67.png)
![alt text](images\images\image-68.png) --> deixem el mateix títol o el detallem i afegim una descripció breu i entenedora :
![alt text](images\images\image-69.png)

A l'acabar --> ![alt text](images\images\image-70.png)

En fer-ho, s'iniciarà automàticament la verificació *ci*
![alt text](images\images\image-71.png)

### 5. Revisió i merge

> Si el contingut de la PR han superat de forma satisfactòria, podem procedir a fer una última comprovació humana i fer merge a la branca principal, *main*

Després d'uns pocs segons, s'ha superat la prova *ci*.
![alt text](images\images\image-72.png)

### 6. Merge a main i publicació automàtica dels canvis amb el job *deploy*

> Un cop realitzat el canvi al *main* s'activarà el mòdul de comprovació CD, que actualitzarà els canvis al nostre site

Ja podem realitzar ![alt text](images\images\image-73.png)

![alt text](images\images\image-74.png) --> ![alt text](images\images\image-75.png)

En fer-ho, automàticament s'executaran les proves CI / CD
(per veure-ho, haurem d'accedir a Actions --> *Merge pull request #...*)


![alt text](images\images\image-76.png)

![alt text](images\images\image-77.png)

![alt text](images\images\image-78.png)



## 7. Afegir requisit de qualitat bàsic (lint)

> Opcional però útil: un linter (lint) és una eina d'anàlisi estàtic que llegeix l'estructura del codi, reconeix patrons d'escriptura i detecta possibles errors i males pràctiques abans d'executar-lo.

Per afegir-lo, s'ha de:

### 0. Canviar de branca

> Amb la branca *main* protegida NO podrem treballar-hi directament. En creem una de nova:

    git checkout -b feat/lint
![alt text](images\images\image-79.png)

### 1. Instal·lem ESLint

    npm.cmd install --save-dev eslint
![alt text](images\images\image-80.png)
![alt text](images\images\image-81.png)
> S'afegeix ESLint a devDependencies i actualitza package-lock.json.

### 2. El configurem

    npx.cmd eslint --init

Ens farà un qüestionari, responem de la següent forma:
![alt text](images\images\image-83.png)

Premem "Intro".

![alt text](images\images\image-84.png)
> JavaScript

"Intro" per seleccionar l'opció.

![alt text](images\images\image-85.png)
> How would you like to use ESLint? → To check syntax and find problems

![alt text](images\images\image-86.png)
> What type of modules does your project use? → JavaScript modules (import/export)

![alt text](images\images\image-87.png)
> Which framework does your project use? → None of these

![alt text](images\images\image-88.png)
> Does your project use TypeScript? → No

![alt text](images\images\image-89.png)
> Where does your code run? → Browser i Node (la web corre al navegador i els tests a Node)

* Seleccionem ambdues opcions prement espai per marcar-la, premem "Intro" per continuar, quan ja tenim ambdues seleccionades

![alt text](images\images\image-90.png)
> Would you like to install them now? → Yes

* Escollim el gestor npm

    ![alt text](images\images\image-91.png)

![alt text](images\images\image-92.png)

### 3. Afegim l'script a package.json

    "scripts": {
    "lint": "eslint .",
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js --runInBand",
    "build": "cp -r src dist"
    }

> Només afegeim la línia *"lint": "eslint .",* **NO toquem test ni build!**

![alt text](images\images\image-93.png)

![alt text](images\images\image-94.png)


### 4. Provem el seu funcionament en local

    npm.cmd run lint
![alt text](images\images\image-95.png)

> Sorgeixen 2 errors perquè cal afegir 2 línies extra al fitxer de configuració global de Jest.

Accedim a aquest buscant un fitxer de nom *eslint.config.js*, present a l'arrel del projecte.

![alt text](images\images\image-96.png) -->

![alt text](images\images\image-97.png)

![alt text](images\images\image-98.png)
> Afeigim el contingut destacat a la imatge anterior i guardem els canvis en el fitxer.

Ha de quedar així:

    globals: {
    ...globals.node,
    ...globals.browser,
    test: "readonly",
    expect: "readonly",
    },

Tornem a executar la prova:

    npm.cmd run lint

![alt text](images\images\image-99.png)

### 5. Afegim el pas al workflow (ci-cd.yml)

***Després de npm ci i abans del build*** afegim:

    - name: Lint
        run: npm run lint

Ha de quedar així:

      - run: npm ci
      - name: Lint
        run: npm run lint
      - run: npm test
      - run: npm run build

![alt text](images\images\image-100.png)

### 6. Finalment: commit local, remot, Pull Request i merge a *main*

    git status
> Comprovem l'estat actual del repositori local

![alt text](images\images\image-101.png)

    git add package.json package-lock.json eslint.config.js .github/workflows/ci-cd.yml
> Afegim els nous fitxers relacionats amb l'addició de Lint

![alt text](images\images\image-102.png)

Comprovem de nou l'estat:
![alt text](images\images\image-103.png)

    git commit -m "feat: afegeix lint amb eslint"
> Realitzem un commit al repositori local

![alt text](images\images\image-104.png)

    git push -u origin feat/lint
> Realitzem un commit al repositori remot (GitHub) a la branca corresponent al nou *feature*

![alt text](images\images\image-105.png)

I repetim el workflow anterior: accedim a GitHub per fer Pull Request...
![alt text](images\images\image-106.png)
![alt text](images\images\image-107.png)
![alt text](images\images\image-108.png)
![alt text](images\images\image-109.png)

Accedim a Actions per veure si es superen les proves...
![alt text](images\images\image-110.png)
![alt text](images\images\image-111.png)
Les proves s'han passat correctament, NO ha estat necessari executar deploy, perquè aquest canvi NO ha afectat al contingut publicat

Accedim a la pestanya de Pull Requests

![alt text](images\images\image-112.png)

![alt text](images\images\image-114.png)

![alt text](images\images\image-115.png)

![alt text](images\images\image-116.png)

![alt text](images\images\image-117.png)

![alt text](images\images\image-118.png)

## 8. Secrets i variables

> **MAI** s'afegiran claus, contrasenyes, hashes, etc al codi NI s'inclouran en commits.

Per afegir-les, farem ús de ***Secrets and variables***

Per accedir-hi posteriorment, s'accedirà des del workflow amb:

    ${{ secrets.NOM_DEL_SECRET }}

## 9. Afegits per pujar de nivell

> Es pot mostrar una matriu de versions (amb Node 22 i 24)

    strategy:
    matrix:
        node: [22, 24]
    ...
    with:
    node-version: ${{ matrix.node }}

### 0. Creem la branca per a la nova feature

    git checkout -b feat/matriu-node

![alt text](images\images\image-119.png)

### 1. Editem el fitxer .github/workflows/ci-cd.yml

Només hem de modificar el job de ci

Afegim el *strategy* just després de *runs-on*, posant la versió a ${{ matrix.node }}

La secció de *ci* del fitxer ha de quedar així:

    ci:
        runs-on: ubuntu-latest
        strategy:
        matrix:
            node: ["22", "24"]
        steps:
        - name: Checkout codi
          uses: actions/checkout@v7

        - name: Node.js ${{ matrix.node }}
            uses: actions/setup-node@v7
            with:
            node-version: ${{ matrix.node }}

        - name: Instal·lar dependències
            run: npm ci

        - name: Lint
            run: npm run lint

        - name: Executar tests
            run: npm test

        - name: Build
            run: npm run build

        - name: Carregar artefacte per a Pages
            if: matrix.node == '24'
            uses: actions/upload-pages-artifact@v5
            with:
            path: "dist"

![alt text](images\images\image-121.png)

![alt text](images\images\image-120.png)

Guardem els canvis al fitxer

### 2. Commit i push

> Afegim el fitxer editat al repositori:

    git add .github/workflows/ci-cd.yml

![alt text](images\images\image-122.png)

> Fem commit al repositori local:

    git commit -m "feat: matriu de versions de Node al job CI"

![alt text](images\images\image-123.png)

> Fem un commit al repositori remot (GitHub)

    git push -u origin feat/matriu-node

![alt text](images\images\image-124.png)

### 3. Pull Request i prova CI

![alt text](images\images\image-125.png)

![alt text](images\images\image-126.png)
![alt text](images\images\image-127.png)

![alt text](images\images\image-128.png)

Al pas de les proves, en CI veurem 2 processos en paral·lel: ci (22) i ci (24), esperem a que ambdós estiguin en verd.
![alt text](images\images\image-129.png)
![alt text](images\images\image-130.png)

### 4. Actualitzem el *ruleset*

En els processos anteriors, ara podríem fer PR i merge sense problema, però ara la regla de ci ens donaria problemes, perquè NO està planejada per avaluar ci en 2 versions diferents.

Per tant, canviarem la norma:

![alt text](images\images\image-131.png) --> ![alt text](images\images\image-132.png) --> ![alt text](images\images\image-133.png)
![alt text](images\images\image-134.png)
![alt text](images\images\image-136.png)
![alt text](images\images\image-137.png)
> Ho canviem, eliminem aquest i afegim ci(22) i ci(24)
![alt text](images\images\image-138.png)

Guardem els canvis:
![alt text](images\images\image-139.png)

### 5. Merge del feature

Retornem a la secció Pull Requests:

![alt text](images\images\image-140.png)

![alt text](images\images\image-141.png)

![alt text](images\images\image-142.png)

![alt text](images\images\image-143.png)

![alt text](images\images\image-144.png)

Per finalitzar el procés complet, fem una última branca per pujar tots els fitxers restants, (corresponents a la documentació dels procediments):

    git checkout -b feat/documentacio-completa

![alt text](images\images\image-145.png)

Afegim tots els fitxers restants:

    git add .

Fem un commit al repositori local:

    git commit -m "feat: documentacio i fitxers"

![alt text](images\images\image-146.png)

Fem un commit a la branca del repositori remot (i repetim el procediment del workflow anterior)

    git push -u origin feat/documentacio-completa

![alt text](images\image-147.png)
![alt text](images\image-148.png)

![alt text](images\image-149.png)

![alt text](images\image-150.png)

![alt text](images\image-151.png)

![alt text](images\image-152.png)

![alt text](images\image-153.png)

![alt text](images\image-154.png)

![alt text](images\image-155.png)
