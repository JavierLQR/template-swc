# ✅ README — Fix de aliases `@app/*` en NestJS (TS `paths`) usando `tsc-alias`

Este proyecto usa aliases de TypeScript (`paths`) como `@app/*`, `@modules/*`, etc.

En **dev** TypeScript entiende estos aliases, pero al compilar a JavaScript y ejecutar con Node (`dist/*`) aparece el error:

```bash
Cannot find module '@app/...'
```

✅ Esto pasa porque **Node.js NO entiende `paths` del `tsconfig`**.  
✅ La solución es reescribir esos imports en build usando **tsc-alias**.

---

## 📌 Requisitos

- Node.js >= 18 (recomendado 20+)
- pnpm (recomendado)

---

# 🚀 Instalación

```bash
pnpm install
```

---

# ✅ Dependencias necesarias para soportar aliases en `dist/`

Instala estas herramientas:

```bash
pnpm add -D tsc-alias concurrently wait-on rimraf
```

📌 ¿Qué hace cada una?

| Paquete | Para qué sirve |
|--------|----------------|
| `tsc-alias` | Reescribe `@app/*` a rutas relativas en `dist/` |
| `concurrently` | Ejecutar procesos en paralelo de manera controlada |
| `wait-on` | Espera a que exista `dist/` antes de correr `tsc-alias` |
| `rimraf` | Borra carpetas (equivalente a `rm -rf`) |

---

# ✅ Scripts recomendados (package.json)

Agrega/asegura estos scripts:

```json
{
  "scripts": {
    "clean": "rimraf dist",

    "build:api": "nest build",
    "build:lambdas": "pnpm run clean && tsc -p tsconfig.build.json && tsc-alias -p tsconfig.build.json",
    "build": "pnpm run build:api && pnpm run build:lambdas",

    "watch:lambdas:tsc": "tsc -p tsconfig.build.json --watch",
    "watch:lambdas:alias": "wait-on dist && tsc-alias -p tsconfig.build.json --watch",

    "start:lambdas": "concurrently -k \"pnpm run watch:lambdas:tsc\" \"pnpm run watch:lambdas:alias\"",

    "start": "nest start",
    "start:api": "nest start --watch",
    "start:dev": "pnpm run start:api & pnpm run start:lambdas",

    "start:prod": "node dist/main"
  }
}
```

---

# ✅ Configuración correcta del tsconfig.build.json

Asegúrate de que tu `tsconfig.build.json` **extienda** el tsconfig base para heredar `paths`:

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist",
    "incremental": true
  },
  "include": ["src/**/*.ts", "apps/**/*.ts"],
  "exclude": ["node_modules", "test", "dist", "**/*.spec.ts"]
}
```

📌 **No redefinas `paths` aquí**, ya que hereda del `tsconfig.json`.

---

# ✅ Cómo correr en desarrollo

Ejecuta API + Lambdas en modo watch:

```bash
pnpm run start:dev
```

✅ Esto hará:

- API Nest con `--watch`
- Lambdas compilando con `tsc --watch`
- `tsc-alias --watch` reescribiendo aliases automáticamente cuando cambian los archivos

---

# ✅ Build de producción

```bash
pnpm run build
```

📌 Importante: el build borra `dist/` antes, compila y reescribe aliases.

---

# ✅ Ejecutar en producción

```bash
pnpm run start:prod
```

---

# ✅ Deploy en Serverless

```bash
pnpm run lambda-deploy:dev
```

(requiere que tengas configurado tu `serverless.yml` y credenciales de AWS)

---

# ✅ Debug / verificación rápida

## 1️⃣ Verifica si aún existen aliases en dist

```bash
grep -R "@app/" dist/src | head
```

✅ Si NO devuelve nada → perfecto  
❌ Si devuelve rutas → `tsc-alias` no se ejecutó o no está leyendo el tsconfig correcto.

---

## 2️⃣ Verifica que `tsc-alias` reescribió correctamente

Ejemplo:

Antes (TS):

```ts
import { EventPublisher } from '@app/shared/...'
```

Después (JS dist):

```js
const { EventPublisher } = require('../../shared/...')
```

---

# 🧠 Explicación del problema (breve)

- TypeScript usa `paths` para resolver imports en compile-time.
- Node.js ignora esos aliases y busca el módulo literalmente.
- `tsc-alias` transforma esos imports para que Node los pueda resolver.

---

# ✅ Troubleshooting

### ❌ Sigo viendo `Cannot find module '@app/...'`

1) Borra dist:

```bash
pnpm run clean
```

2) Rebuild:

```bash
pnpm run build:lambdas
```

3) Verifica:

```bash
grep -R "@app/" dist/src | head
```

---

# ✅ Bonus (script para chequear que no queden aliases)

Puedes agregar esto al package.json:

```json
"check:aliases": "grep -R \"@app/\" dist/src && exit 1 || echo \"✅ no aliases\""
```

y luego:

```bash
pnpm run check:aliases
```

---

## ✅ Listo 🎉
Con esto ya puedes usar aliases como `@app/*` sin errores en runtime, tanto en local como en producción y lambdas.
