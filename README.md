# Proyecto Firebase — Eventos y Ayudas de Emprendimiento

Este proyecto contiene un backend basado en Firebase que expone endpoints REST para:

1. Listado de eventos (GET `/api/events`)
2. Detalle de evento (GET `/api/events/:id`)
3. Listado de ayudas/subvenciones (GET `/api/ayudas`)
4. Versionado de la aplicación (GET `/api/version`)

El proyecto utiliza Cloud Functions con Express y Firestore para almacenamiento de datos, y un script de seed para generar datos de prueba.

---

### Requisitos Previos

- **Node.js LTS** (v18+ recomendado)
- **Firebase CLI**
- **Cuenta de Firebase y proyecto creado**

Verifica instalación:

```bash
node -v
npm -v
firebase --version
```

---

### Estructura del Proyecto

```
firebase-events/
├─ firebase.json
├─ .firebaserc
├─ firestore.rules
├─ firestore.indexes.json
├─ .gitignore
├─ functions/
│  ├─ package.json
│  └─ index.js        # Endpoints con Express
└─ scripts/
   └─ seed.js         # Script para poblar datos de prueba
```

---

### Instalación y Configuración

1. Clonar el proyecto o descargarlo en tu escritorio.
2. Acceder a la carpeta del proyecto:

```bash
cd ~/Desktop/firebase-events
```

3. Instalar dependencias de funciones:

```bash
cd functions
npm install
cd ..
```

4. Inicializar Firebase y seleccionar el proyecto:

```bash
firebase login
firebase use --add
```

---

### Emulador Local

Para probar localmente sin desplegar:

```bash
firebase emulators:start
```

- **Firestore:** puerto 8080  
- **Functions:** puerto 5001  
- **UI del emulador:** puerto 4000  

Para poblar datos de prueba:

**mac/linux:**

```bash
export FIRESTORE_EMULATOR_HOST=localhost:8080
node scripts/seed.js
```

**windows (PowerShell):**

```powershell
$env:FIRESTORE_EMULATOR_HOST="localhost:8080"
node scripts/seed.js
```

Esto generará:

- 100 eventos en `events`
- 10 ayudas en `ayudas`
- Documento `current` en `app_version`

---

### Endpoints

#### 1. Listado de Eventos

`GET /api/events`

Query Params: `page`, `per_page`, `category`, `organizer`, `weekday`, `time`, `cursor`

#### 2. Detalle de Evento

`GET /api/events/:id`

Devuelve toda la información del evento, incluyendo `venue`, `price`, `description`, `hashtags`, `url`, `start_datetime`, `end_datetime`.

#### 3. Listado de Ayudas

`GET /api/ayudas`

Devuelve array de ayudas con campos: `amount`, `image`, `category`, `title`, `description`, `deadline`, `area`, `provider`, `requirements`, `official_url`.

#### 4. Versionado de la Aplicación

`GET /api/version`

Devuelve `{ android: "X.Y.Z", ios: "X.Y.Z" }` desde Firestore.

---

### Despliegue a Firebase

```bash
firebase deploy --only functions,firestore:rules,firestore:indexes
```

La URL base para los endpoints será algo como:

```
https://<REGION>-<PROJECT_ID>.cloudfunctions.net/api
```

---

### Recomendaciones

- Mantener consistencia en Firestore (`events` con `datetime`, `end_datetime`, `hashtags`, `url`).
- Para muchos eventos, preferir **cursor-based pagination** para eficiencia.
- Actualizar versiones de la app desde Firestore en `app_version/current` sin redeploy.
- Revisar reglas de seguridad según necesidad de autenticación.

---

### Testing y Cambios

- Se puede usar Postman, Insomnia o cualquier cliente HTTP para probar los endpoints localmente.
- Modificar/añadir campos en `seed.js` según pruebas necesarias.
- Emulador permite iterar rápido sin afectar producción.

---

### Contacto y Documentación

Para dudas sobre el proyecto, referencias a Firebase o estructura de datos, consultar la documentación oficial de Firebase Functions y Firestore:

- [Firebase Functions](https://firebase.google.com/docs/functions)
- [Cloud Firestore](https://firebase.google.com/docs/firestore)# wherum-firebase
