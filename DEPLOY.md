# Desplegar Chapas 3D en Vercel (y subirlo a GitHub)

El proyecto es **100 % estático**: `index.html` + `styles.css`, sin build, sin dependencias npm.
Vercel lo detecta como *Other* y lo sirve tal cual. `vercel.json` solo añade cabeceras de
seguridad y evita que el HTML se quede cacheado tras un deploy.

> **Requisito en este equipo:** el CLI necesita tu sesión. Aquí no hay `vercel` ni `gh`
> instalados ni tokens guardados, así que el login lo tienes que autorizar tú una vez
> (navegador) o pegar un token. Después ya todo es automático.

---

## Opción A — Arrastrar la carpeta (la más rápida, sin terminal)

1. Entra en <https://vercel.com/new> con tu cuenta.
2. Pestaña **Deploy without Git** / arrastra la carpeta del proyecto a la zona de subida.
3. *Project name*: `juego-chapas-3d` → **Deploy**.
4. Te queda en `https://juego-chapas-3d.vercel.app`.

No hay nada que configurar: *Framework Preset* = Other, *Build Command* vacío,
*Output Directory* = la raíz.

---

## Opción B — Vercel CLI (desde PowerShell, en esta carpeta)

```powershell
cd C:\Users\chuchivic\.cline\data\workspaces\chat\juego-chapas-3d

# 1) Login: abre el navegador y confirma (solo la primera vez)
npx --yes vercel@latest login

# 2) Primer deploy -> crea el proyecto y pregunta nombre/ajustes (acepta los valores por defecto)
npx --yes vercel@latest

# 3) Deploy a producción, sin preguntas
npx --yes vercel@latest --prod
```

Si prefieres no hacer login interactivo (CI, otra máquina), crea un token en
<https://vercel.com/account/tokens> y usa:

```powershell
npx --yes vercel@latest --prod --yes --token $env:VERCEL_TOKEN
```

La primera ejecución crea `.vercel/` (ignorada por `.gitignore`) con el id del proyecto;
a partir de ahí `vercel --prod` siempre publica sobre el mismo proyecto.

---

## Opción C — GitHub + Vercel (deploy automático en cada push)

### C.1 Crear el repo y subir

El repo local ya está inicializado y con el primer commit hecho. Solo falta el remoto:

```powershell
cd C:\Users\chuchivic\.cline\data\workspaces\chat\juego-chapas-3d

git remote add origin https://github.com/TU_USUARIO/juego-chapas-3d.git
git branch -M main
git push -u origin main
```

Crea antes el repo vacío en <https://github.com/new> (sin README, sin .gitignore) o usa el
GitHub CLI:

```powershell
winget install --id GitHub.cli -e      # instala gh (una vez)
gh auth login                          # login en el navegador (una vez)
gh repo create juego-chapas-3d --public --source . --remote origin --push
```

### C.2 Conectar Vercel al repo

1. <https://vercel.com/new> → **Import Git Repository** → elige `juego-chapas-3d`.
   (Si el repo es privado, antes autoriza a Vercel para tu cuenta de GitHub.)
2. Settings sugeridos: *Framework Preset* `Other`, *Build Command* vacío,
   *Output Directory* `./`, *Install Command* vacío.
3. **Deploy**. A partir de aquí cada `git push` a `main` publica solo.

---

## Comprobaciones después del deploy

* La URL responde `200` y el título es “Chapas 3D — tira y suelta”.
* `https://TU-DOMINIO/vercel.svg` no existe (correcto) pero `styles.css` sí carga con
  `Content-Type: text/css`.
* `index.html` debe devolver `cache-control: public, max-age=0, must-revalidate`
  (lo pone `vercel.json`).
* En DevTools → Network, `three.module.js` se descarga de `unpkg.com` con `200`.

## Notas

* **Sin variables de entorno.** No hay API keys ni backend.
* **Dependencia externa:** three.js r160 se carga del CDN de unpkg (ver el `importmap` de
  `index.html`). Si algún día quieres que el juego funcione sin internet, descarga
  `three.module.js` a `vendor/three.module.js` y cambia el `importmap` a esa ruta relativa;
  entonces el deploy queda autocontenido.
* **Dominio propio:** Vercel → Project → *Settings* → *Domains* → *Add*, y apunta el DNS
  (`A 76.76.21.21` para el dominio raíz, `CNAME cname.vercel-dns.com` para `www`).
* **Rama de producción:** Vercel publica `main` en producción y el resto de ramas como
  *Preview Deployments* con URL propia.
* `localStorage` guarda récord y preferencia de música: es por navegador y por dominio, así
  que el récord de `file://` no se hereda en el dominio de Vercel.
