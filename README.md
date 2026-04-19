# EcoPanel — Piloto v0.1

Dashboard de indicadores macroeconómicos de Chile conectado al Banco Central.

## Estructura del proyecto

```
ecopanel/
├── api/
│   └── bcentral.js      ← Proxy a la API del Banco Central (Vercel Function)
├── public/
│   └── index.html       ← Dashboard principal
├── vercel.json          ← Configuración de Vercel
└── README.md
```

## Cómo subir a Vercel (paso a paso)

### 1. Crear cuenta en GitHub
Si no tienes, regístrate en https://github.com

### 2. Crear repositorio nuevo
- Ve a https://github.com/new
- Nombre: `ecopanel`
- Público o privado (da igual)
- Crea el repositorio

### 3. Subir los archivos
Puedes hacerlo arrastrando los archivos en la interfaz web de GitHub,
o usando Git desde tu computador:

```bash
git init
git add .
git commit -m "EcoPanel piloto v0.1"
git remote add origin https://github.com/TU_USUARIO/ecopanel.git
git push -u origin main
```

### 4. Conectar con Vercel
- Ve a https://vercel.com y crea cuenta con tu GitHub
- Haz clic en "New Project"
- Importa el repositorio `ecopanel`
- Haz clic en "Deploy" (sin cambiar nada más)

### 5. Agregar tus credenciales del Banco Central
Esto es MUY IMPORTANTE — sin esto la API no funciona.

En Vercel, ve a tu proyecto → Settings → Environment Variables y agrega:

| Variable | Valor |
|---|---|
| `BCENTRAL_USER` | tu email registrado en si3.bcentral.cl |
| `BCENTRAL_PASS` | tu contraseña del Banco Central |

Luego ve a Deployments → haz clic en los tres puntos → "Redeploy".

### 6. ¡Listo!
Tu dashboard estará en: `https://ecopanel.vercel.app` (o similar)

## Series disponibles

| Indicador | Código |
|---|---|
| IMACEC | `F032.IMC.IND.Z.Z.EP18.Z.Z.0.M` |
| (más por agregar) | — |

## Agregar más indicadores

Edita `public/index.html` y agrega nuevas constantes de series
al inicio del script, luego llama a `fetchSeries()` con el nuevo código.
