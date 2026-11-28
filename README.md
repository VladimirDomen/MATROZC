# Rozcestník camp.sk/MAT/

`index.html` je úvodná stránka `https://camp.sk/MAT/` s odkazmi na `MATEMATIKA/` a `FYZIKA/`.

- Priečinok `C:\xampp\htdocs\MAT` zodpovedá `public_html/MAT/` na hostingu. Repozitár sleduje len
  `index.html`, `README.md`, `.gitignore` a `.github/` – priečinky `MATEMATIKA/` a `FYZIKA/`
  sú samostatné repozitáre s vlastným workflowom „Nahrať na web“.
- Stránka je samostatná (vlastné CSS, písma z Google Fonts). Počet hodín pri predmetoch si načíta
  z `MATEMATIKA/spolocne/plan.js` a `FYZIKA/spolocne/plan.js` (ak sa nenačíta, počet sa nezobrazí).
- Zvolený jazyk (SK/EN) sa prenesie do odkazu na predmet ako `?lang=…`.
  Úvodné stránky predmetov majú odkaz späť „← Matematika a fyzika“ (`../?lang=…`).

## Nahratie na web

Workflow `.github/workflows/nahrat-na-web.yml` sa spustí pri pushnutí do `main` (alebo ručne
v Actions → „Nahrať na web“) a cez SFTP nahrá **len `index.html`** do `public_html/MAT/`.
Nič iné na serveri nemení ani nemaže.

Potrebné nastavenie:
- FTP účet na hostingu (`camp.sk.MATROZC`) s adresárom `public_html/MAT`, **bez FTP štítu**
  (GitHub Actions nebežia zo slovenských ani českých IP adries).
- Heslo k nemu v GitHube ako secret `FTP_HESLO` (Settings → Secrets and variables → Actions).
  Kým secret chýba, workflow nič nenahrá a len to oznámi.
