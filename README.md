# Minino - Plataforma de Adopcion de Gatitos

Aplicacion web para la gestion de adopciones de gatitos. Permite visualizar gatitos disponibles, registrar nuevos gatitos, registrar hogares adoptivos, agendar citas con el veterinario y consultar estadisticas de adopcion. Incluye tema claro y oscuro.

## Tecnologias

| Tecnologia | Version | Uso |
|---|---|---|
| Angular | 22.1 | Framework principal (standalone components) |
| TypeScript | 6.0 | Lenguaje |
| Tailwind CSS | 4.1 | Estilos (tema Dracula claro/oscuro) |
| sql.js | 1.13 | Base de datos SQLite en el navegador |
| Leaflet | 1.9.4 | Mapas interactivos (OpenStreetMap) |
| Vitest | 4.0 | Testing |
| pnpm | 10.33 | Gestor de paquetes |

## Requisitos previos

- Node.js en una version compatible con Angular 22
- pnpm >= 10 (`corepack enable` activa la version definida en `package.json`)

## Instalacion

```bash
git clone <repo-url>
cd Minino
pnpm install
```

## Ejecucion

```bash
# Desarrollo
pnpm start          # equivale a ng serve

# Build de produccion
pnpm build

# Build en modo watch (desarrollo)
pnpm watch
```

La aplicacion estara disponible en `http://localhost:4200`.

## Estructura del proyecto

```
src/app/
├── auth/                                  # Modulo de autenticacion
│   ├── guards/
│   │   └── auth.guard.ts                  # Guard funcional (protege rutas)
│   ├── pages/
│   │   ├── login-page/                    # Inicio de sesion
│   │   ├── register-page/                 # Registro de usuario
│   │   └── forgot-password-page/          # Recuperacion de contrasena
│   └── services/
│       ├── auth.service.ts                # Estado de sesion y operaciones de auth
│       └── database.service.ts            # Gestion de SQLite (sql.js)
│
├── home/                                  # Modulo principal
│   ├── pages/
│   │   ├── home-page/                     # Pagina principal con carrusel y mapa
│   │   ├── navbar/                        # Barra de navegacion responsive
│   │   ├── cat-card/                      # Tarjeta de gatito
│   │   ├── adoption-map/                  # Mapa Leaflet de hogares adoptivos
│   │   ├── stats/                         # Panel de estadisticas
│   │   ├── register-cat-page/             # Registro de gatitos
│   │   ├── register-home-page/            # Registro de hogares adoptivos
│   │   └── register-appointment-page/     # Registro de citas veterinarias
│   └── services/
│       ├── cats.service.ts                # Gatitos, hogares y estadisticas
│       └── appointments.service.ts        # Citas veterinarias
│
├── services/
│   └── theme.service.ts                   # Tema claro / oscuro
├── utils/images/                          # Imagenes fuente de gatitos
├── app.ts                                 # Componente raiz
├── app.routes.ts                          # Configuracion de rutas
└── app.config.ts                          # Configuracion de Angular

public/images/                             # Imagenes servidas de los gatitos iniciales
```

## Rutas

| Ruta | Componente | Guard | Descripcion |
|---|---|---|---|
| `/login` | LoginPageComponent | - | Inicio de sesion |
| `/register` | RegisterPage | - | Registro de usuario |
| `/forgot-password` | ForgotPasswordPageComponent | - | Recuperar contrasena |
| `/home` | HomePageComponent | authGuard | Pagina principal |
| `/register-cat` | RegisterCatPageComponent | authGuard | Registrar gatito |
| `/register-home` | RegisterHomePageComponent | authGuard | Registrar hogar adoptivo |
| `/register-appointment` | RegisterAppointmentPageComponent | authGuard | Registrar cita veterinaria |

Todas las rutas usan lazy loading. Las rutas `/**` y `/` redirigen a `/login`.

## Base de datos

La aplicacion usa SQLite en el navegador mediante sql.js. La base de datos se persiste en `localStorage` con la clave `minino_db` tras cada escritura.

### Tablas

**users**

| Columna | Tipo | Restriccion |
|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| name | TEXT | NOT NULL |
| email | TEXT | NOT NULL UNIQUE |
| password | TEXT | NOT NULL |
| created_at | TEXT | DEFAULT datetime('now') |

**cats**

| Columna | Tipo | Restriccion |
|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| name | TEXT | NOT NULL |
| breed | TEXT | NOT NULL |
| age_months | INTEGER | NOT NULL |
| description | TEXT | NOT NULL |
| image_url | TEXT | NOT NULL (ruta o data URL en base64) |
| adopted | INTEGER | DEFAULT 0 |

**adoption_homes**

| Columna | Tipo | Restriccion |
|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| owner_name | TEXT | NOT NULL |
| cat_name | TEXT | NOT NULL |
| lat | REAL | NOT NULL |
| lng | REAL | NOT NULL |
| adopted_at | TEXT | DEFAULT datetime('now') |

**vet_appointments**

| Columna | Tipo | Restriccion |
|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| cat_name | TEXT | NOT NULL |
| vet_name | TEXT | NOT NULL |
| clinic | TEXT | NOT NULL |
| appointment_date | TEXT | NOT NULL |
| reason | TEXT | NOT NULL |
| status | TEXT | DEFAULT 'pendiente' |
| created_at | TEXT | DEFAULT datetime('now') |

### Datos iniciales (seed)

Al iniciar por primera vez, se insertan automaticamente:

- **10 gatitos**: Luna, Milo, Canela, Simba, Nina, Felix, Cleo, Tomas, Mia, Pancho
- **6 hogares adoptivos** ubicados en el Canton Mejia, Ecuador: Machachi, Aloasi, Tambillo, El Chaupi, Cutuglagua, Uyumbicho

> Las fotos de los gatitos registrados desde el formulario se guardan como data URL dentro de la base de datos, por lo que ocupan espacio en `localStorage` (limite tipico de ~5 MB por origen). Si se excede la cuota, la escritura en `localStorage` se omite sin romper la app.

## Componentes

### Autenticacion

- **LoginPageComponent**: Formulario con email y contrasena. Validacion reactiva en tiempo real. Redirige a `/home` tras login exitoso.
- **RegisterPage**: Formulario con nombre, email, contrasena y confirmacion. Validador personalizado para verificar que las contrasenas coincidan.
- **ForgotPasswordPageComponent**: Formulario de email para recuperar contrasena. Siempre retorna exito para evitar enumeracion de emails.

### Pagina principal

- **HomePageComponent**: Layout con dos secciones:
  - **Carrusel de gatitos**: Muestra 3 cards simultaneas (la central mas grande). Navegacion con botones anterior/siguiente e indicadores de puntos. En mobile solo se ve la card central.
  - **Mapa y estadisticas**: Mapa Leaflet con markers de hogares adoptivos y panel de 4 estadisticas (total, adoptados, en espera, hogares).

- **NavbarComponent**: Barra de navegacion fija con el nombre de la app, enlaces a registrar gatito, registrar hogar y registrar cita, boton para alternar tema claro/oscuro, nombre del usuario y boton de cerrar sesion. En mobile muestra menu hamburguesa.

- **CatCardComponent**: Tarjeta con imagen, nombre, raza, edad formateada y descripcion del gatito.

- **AdoptionMapComponent**: Mapa interactivo Leaflet centrado en Canton Mejia. Muestra markers con popups que indican el nombre del gato y su adoptante. Se inicializa fuera de la zona de Angular para mejor rendimiento.

- **StatsComponent**: Grid 2x2 con tarjetas de estadisticas coloreadas (purpura, verde, naranja, cyan).

### Formularios de registro

Los tres formularios comparten el mismo patron: validacion reactiva al enviar, boton **Cancelar** que vuelve a `/home` y, tras guardar, una pantalla de confirmacion con opcion de registrar otro o volver al inicio.

- **RegisterCatPageComponent**: Registra un gatito disponible para adopcion. Campos: nombre, raza, edad en meses (minimo 1), caracter/descripcion y foto (JPG, PNG o WebP) con vista previa.

- **RegisterHomePageComponent**: Registra un hogar adoptivo. Campos de texto (nombre del dueno y del gato) y un mapa interactivo donde se hace click para seleccionar la ubicacion.

- **RegisterAppointmentPageComponent**: Agenda una cita con el veterinario. Campos: nombre del gatito, veterinario, clinica/hospital, fecha y hora (`datetime-local`) y motivo de la consulta. La confirmacion muestra el resumen de la cita con la fecha formateada en `es-EC`.

## Servicios

### AuthService

Maneja el estado de autenticacion mediante Angular Signals.

```typescript
// Estado reactivo
readonly user: Signal<User | null>       // Usuario actual
readonly isLoggedIn: Signal<boolean>     // Computed: hay sesion activa

// Operaciones
register(name, email, password)          // Crear cuenta
login(email, password)                   // Iniciar sesion
forgotPassword(email)                    // Recuperar contrasena
logout()                                 // Cerrar sesion
```

Persiste la sesion en `localStorage` con la clave `minino_user`.

### DatabaseService

Abstraccion sobre sql.js para operaciones SQLite.

```typescript
whenReady(): Promise<void>               // Esperar inicializacion
run(sql, params?)                        // INSERT/UPDATE/DELETE (persiste en localStorage)
get(sql, params?): any                   // SELECT una fila
getAll(sql, params?): any[]              // SELECT multiples filas
count(sql, params?): number              // COUNT
```

### CatsService

Operaciones de datos sobre gatitos y hogares.

```typescript
getCats(): Cat[]                         // Gatitos no adoptados
getAdoptionHomes(): AdoptionHome[]       // Hogares registrados
addCat(name, breed, ageMonths, description, imageUrl)  // Registrar gatito
addHome(owner, cat, lat, lng)            // Registrar hogar
getStats(): AdoptionStats                // Estadisticas de adopcion
```

### AppointmentsService

Operaciones sobre citas veterinarias.

```typescript
addAppointment(catName, vetName, clinic, appointmentDate, reason)  // Agendar cita
getAppointments(): VetAppointment[]      // Citas ordenadas por fecha ascendente
```

### ThemeService

Gestiona el tema claro/oscuro con un signal.

```typescript
readonly theme: WritableSignal<'dark' | 'light'>
toggle()                                 // Alterna entre claro y oscuro
```

Al iniciar usa el tema guardado en `localStorage` (clave `minino-theme`); si no existe, respeta `prefers-color-scheme` del sistema. El tema se aplica con el atributo `data-theme` en `<html>`.

## Diseno responsive

La aplicacion es responsive y se adapta a tres breakpoints:

| Breakpoint | Ancho minimo | Dispositivo |
|---|---|---|
| base | 0px | Celulares |
| `sm:` | 640px | Celulares grandes / tablets pequenas |
| `md:` | 768px | Tablets |
| `lg:` | 1024px | Desktop |

### Adaptaciones por pantalla

- **Navbar**: Menu completo en desktop, hamburguesa en mobile
- **Carrusel**: 3 cards en tablet/desktop, 1 card en mobile
- **Mapa + Stats**: Lado a lado en desktop (60/40), apilados en mobile
- **Formularios**: Cards mas compactas en mobile, mas amplias en desktop; botones apilados en mobile y en fila desde `sm:`
- **Inputs**: Padding y tamano de texto ajustados por breakpoint

## Tema visual

La aplicacion usa la paleta **Dracula** implementada como variables CSS del `@theme` de Tailwind en [src/styles.css](src/styles.css). El tema claro redefine las mismas variables bajo `:root[data-theme="light"]`, por lo que los componentes no necesitan clases distintas por tema.

| Variable | Oscuro | Claro | Uso |
|---|---|---|---|
| `dracula-bg` | `#282a36` | `#f5f5f7` | Fondo principal |
| `dracula-current` | `#44475a` | `#e2e2ea` | Fondo secundario / cards |
| `dracula-fg` | `#f8f8f2` | `#1e1e2e` | Texto principal |
| `dracula-comment` | `#6272a4` | `#5a6a9a` | Texto secundario |
| `dracula-purple` | `#bd93f9` | `#6d28d9` | Color primario / titulos |
| `dracula-pink` | `#ff79c6` | `#b5006e` | Hover / acentos |
| `dracula-cyan` | `#8be9fd` | `#007a8c` | Enlaces |
| `dracula-green` | `#50fa7b` | `#1d7a40` | Exito / confirmaciones |
| `dracula-red` | `#ff5555` | `#b91c1c` | Errores / eliminar |
| `dracula-orange` | `#ffb86c` | `#c25e00` | Advertencias |
| `dracula-yellow` | `#f1fa8c` | `#8a6000` | Resaltado |

El fondo de la aplicacion incluye un patron de la silueta de un gatito dibujado con lineas SVG en color purpura con baja opacidad.

## Arquitectura

- **Standalone components**: Todos los componentes son standalone (sin NgModules)
- **Lazy loading**: Todas las rutas cargan componentes de forma diferida
- **Signals**: Estado reactivo con Angular Signals y computed values
- **OnPush**: Todas las vistas usan `ChangeDetectionStrategy.OnPush`
- **Client-side only**: No hay backend; todos los datos viven en el navegador
- **Persistencia**: localStorage para base de datos, sesion de usuario y preferencia de tema

---

### Flujo de navegacion

```mermaid
flowchart LR
    Browser[/"URL del navegador"/] --> Router{Angular Router}
    Router -->|"/ · /**"| Redir["→ /login"]
    Router -->|"/login"| Login[LoginPageComponent]
    Router -->|"/register"| Register[RegisterPage]
    Router -->|"/forgot-password"| Forgot[ForgotPasswordPageComponent]
    Router -->|"/home · /register-cat · /register-home · /register-appointment"| Guard{authGuard}
    Guard -->|"no autenticado"| Redir
    Guard -->|"autenticado"| Protected["Rutas protegidas"]
    Protected --> Home[HomePageComponent]
    Protected --> RegCat[RegisterCatPageComponent]
    Protected --> RegHome[RegisterHomePageComponent]
    Protected --> RegAppt[RegisterAppointmentPageComponent]
    Redir --> Login
```

---

### Jerarquia de componentes

```mermaid
graph TD
    App["App (raiz)"] --> RouterOutlet["RouterOutlet"]

    RouterOutlet --> Login["LoginPageComponent"]
    RouterOutlet --> Register["RegisterPage"]
    RouterOutlet --> Forgot["ForgotPasswordPageComponent"]
    RouterOutlet --> Home["HomePageComponent"]
    RouterOutlet --> RegCat["RegisterCatPageComponent"]
    RouterOutlet --> RegHome["RegisterHomePageComponent"]
    RouterOutlet --> RegAppt["RegisterAppointmentPageComponent"]

    Home --> Navbar["NavbarComponent"]
    Home --> CatCard["CatCardComponent ×3"]
    Home --> AdoptionMap["AdoptionMapComponent"]
    Home --> Stats["StatsComponent"]

    RegCat --> Navbar
    RegHome --> Navbar
    RegAppt --> Navbar

    style CatCard fill:#6272a4,color:#f8f8f2
    style AdoptionMap fill:#6272a4,color:#f8f8f2
    style Stats fill:#6272a4,color:#f8f8f2
```

---

### Capas de la aplicacion y dependencias de servicios

```mermaid
graph TB
    subgraph Datos["Capa de datos"]
        DB["DatabaseService\nsql.js — SQLite en memoria\nPersistido en localStorage"]
    end

    subgraph Servicios["Capa de servicios"]
        Auth["AuthService\nSesion · Signals"]
        Cats["CatsService\nGatitos · Hogares · Stats"]
        Appts["AppointmentsService\nCitas veterinarias"]
        Theme["ThemeService\nTema claro / oscuro"]
    end

    subgraph UIAuth["UI — Autenticacion"]
        Login["LoginPageComponent"]
        Regist["RegisterPage"]
        Forgot["ForgotPasswordPageComponent"]
    end

    subgraph UIHome["UI — Home"]
        Navbar["NavbarComponent"]
        Home["HomePageComponent"]
        RegCat["RegisterCatPageComponent"]
        RegHome["RegisterHomePageComponent"]
        RegAppt["RegisterAppointmentPageComponent"]
    end

    subgraph Presentacionales["Componentes presentacionales"]
        CatCard["CatCardComponent"]
        Map["AdoptionMapComponent"]
        Stats["StatsComponent"]
    end

    DB --> Auth
    DB --> Cats
    DB --> Appts
    Auth --> Login
    Auth --> Regist
    Auth --> Forgot
    Auth --> Navbar
    Theme --> Navbar
    Cats --> Home
    Cats --> RegCat
    Cats --> RegHome
    Appts --> RegAppt
    DB --> Home
    DB --> RegCat
    DB --> RegHome
    DB --> RegAppt
```

---

### Flujo de datos

```mermaid
flowchart TD
    LS[("localStorage\nminino_db")] -->|"restaura al iniciar"| DB
    DB["DatabaseService\nSQLite en memoria"] -->|"persiste en cada escritura"| LS

    DB -->|"getAll · get · count"| Auth["AuthService"]
    DB -->|"getAll · count"| Cats["CatsService"]
    DB -->|"run · getAll"| Appts["AppointmentsService"]

    Auth -->|"user signal"| Navbar["NavbarComponent"]
    Auth -->|"isLoggedIn"| Guard["authGuard"]
    Theme["ThemeService"] -->|"theme signal"| Navbar
    Theme <-->|"minino-theme"| LSTheme[("localStorage")]

    Cats -->|"getCats()"| Home["HomePageComponent"]
    Cats -->|"getAdoptionHomes()"| Home
    Cats -->|"getStats()"| Home
    Cats -->|"addCat()"| RegCat["RegisterCatPageComponent"]
    Cats -->|"addHome()"| RegHome["RegisterHomePageComponent"]
    Appts -->|"addAppointment()"| RegAppt["RegisterAppointmentPageComponent"]

    Home -->|"input: cat"| CatCard["CatCardComponent"]
    Home -->|"input: homes"| Map["AdoptionMapComponent"]
    Home -->|"input: stats"| Stats["StatsComponent"]
```

---

### Esquema de base de datos

```mermaid
erDiagram
    users {
        INTEGER id PK
        TEXT name
        TEXT email
        TEXT password
        TEXT created_at
    }
    cats {
        INTEGER id PK
        TEXT name
        TEXT breed
        INTEGER age_months
        TEXT description
        TEXT image_url
        INTEGER adopted
    }
    adoption_homes {
        INTEGER id PK
        TEXT owner_name
        TEXT cat_name
        REAL lat
        REAL lng
        TEXT adopted_at
    }
    vet_appointments {
        INTEGER id PK
        TEXT cat_name
        TEXT vet_name
        TEXT clinic
        TEXT appointment_date
        TEXT reason
        TEXT status
        TEXT created_at
    }
```

Las tablas no tienen claves foraneas: `adoption_homes` y `vet_appointments` referencian al gatito por nombre (`cat_name`).

## Testing

```bash
pnpm test           # equivale a ng test
```

Usa Vitest como test runner con jsdom.
