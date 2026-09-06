# Dictadura Arquitectónica y de Programación

## Dashboard E-Sports

> Documento normativo del proyecto.
>
> Reúne las reglas arquitectónicas obligatorias y las decisiones estructurales aprobadas para mantener una implementación uniforme.

---

# 1. Principios generales

## 1.1 Objetivo

La arquitectura debe mantener separación de responsabilidades, evitar acceso descontrolado a datos y asegurar que todos los integrantes implementen el proyecto siguiendo la misma estructura.

## 1.2 Prioridad

Cuando exista un conflicto entre una recomendación externa y una regla de este documento, prevalece la arquitectura aprobada por el equipo.

> Una recomendación de una IA, tutorial o "best practice" genérica no modifica por sí sola una decisión arquitectónica aprobada.

---

# 2. Arquitectura

> **[DICTADURA]**

## 2.1 Flujo obligatorio

El flujo de datos debe seguir estrictamente:

```text
View
  ↓
Pinia Store
  ↓
Service
  ↓
LocalStorage
```

No se permite saltar capas.

### Prohibido

```text
View → LocalStorage
Component → LocalStorage
Store → LocalStorage
View → Service
```

## 2.2 Responsabilidades

| Capa | Responsabilidad |
|---|---|
| View | Página y coordinación de la interfaz |
| Component | UI reutilizable |
| Store | Estado compartido y comunicación con Services |
| Service | Datos, CRUD, persistencia y consultas |
| Model | Entidad de dominio |
| Type | DTOs y tipos auxiliares |
| Router | Navegación y guards |
| Data | Datos ficticios iniciales |

## 2.3 Sustituibilidad

La persistencia debe estar encapsulada en Services para permitir que posteriormente LocalStorage pueda sustituirse por una API sin modificar masivamente las Views.

---

# 3. Estructura del proyecto

> **[DICTADURA]**

La estructura arquitectónica aprobada es:

```text
src/
├── assets/
│   └── styles/
│       └── main.css
├── components/
│   ├── common/
│   │   ├── AppNavbar.vue
│   │   ├── DataTable.vue
│   │   ├── FilterSelect.vue
│   │   ├── StatCard.vue
│   │   └── EntityFormModal.vue
│   └── charts/
│       └── ChartPanel.vue
├── data/
│   └── seedData.ts
├── models/
│   ├── User.ts
│   ├── Player.ts
│   ├── Team.ts
│   └── Match.ts
├── types/
│   ├── auth.types.ts
│   ├── storage.types.ts
│   ├── table.types.ts
│   └── chart.types.ts
├── services/
│   ├── AuthService.ts
│   ├── UserService.ts
│   ├── PlayerService.ts
│   ├── TeamService.ts
│   ├── MatchService.ts
│   ├── InitializationService.ts
│   └── storageKeys.ts
├── stores/
│   ├── auth.store.ts
│   ├── user.store.ts
│   ├── player.store.ts
│   ├── team.store.ts
│   └── match.store.ts
├── router/
│   └── index.ts
└── views/
    ├── HomeView.vue
    ├── LoginView.vue
    ├── DashboardView.vue
    ├── PlayersView.vue
    ├── TeamsView.vue
    ├── MatchesView.vue
    ├── LeaderboardView.vue
    └── admin/
        ├── AdminUsersView.vue
        └── AdminPlayersView.vue
```

No se deben crear nuevas capas arquitectónicas o carpetas equivalentes sin aprobación.

---

# 4. Modelo de dominio

> **[DICTADURA]**

## 4.1 Entidades permitidas

El dominio estará compuesto exclusivamente por:

```text
User
Player
Team
Match
```

No se deben crear nuevas entidades de dominio sin aprobación del arquitecto.

## 4.2 Encapsulamiento

Los Models serán clases de dominio y utilizarán atributos privados. Cuando corresponda, el acceso se realizará mediante getters y setters.

## 4.3 Player - Team

Para el alcance actual:

```text
Player → Team
Team → Player[]
```

Un jugador pertenece a un único equipo.

No se implementará historial de equipos en este entregable.

## 4.4 Team

Conceptualmente:

```text
Team {
    id
    name
    followers
    country
    createdAt
    updatedAt
    players: Player[]
}
```

`Team` no tendrá `matches: Match[]`.

## 4.5 Match

Conceptualmente:

```text
Match {
    id
    game
    date
    team1
    team2
    winner
}
```

`game` representa el videojuego en el que se disputó la partida.

No se creará una entidad `Game` independiente para este proyecto.

## 4.6 Team - Match

La partida mantiene:

```text
team1
team2
winner
```

`winner` debe corresponder a uno de los dos equipos participantes.

No se agregará `Team.matches` únicamente para representar esta relación.

---

# 5. Persistencia

> **[DICTADURA]**

## 5.1 LocalStorage

Solo los Services pueden acceder directamente a LocalStorage.

No se permite acceso directo desde Views, Components, Stores, Models, Router o Data.

## 5.2 DTOs

Las relaciones se persistirán mediante IDs cuando sea necesario para evitar ciclos JSON.

Ejemplo:

```typescript
PlayerStorageDTO {
    teamId: string
}

TeamStorageDTO {
    playerIds: string[]
}

MatchStorageDTO {
    team1Id: string
    team2Id: string
    winnerId: string
}
```

Los DTOs estarán en `src/types/`.

Los DTOs no son entidades de dominio.

## 5.3 Reconstrucción

La conversión seguirá:

```text
LocalStorage
    ↓
Storage DTO
    ↓
Service
    ↓
Domain Model
```

y será responsabilidad de los Services.

---

# 6. Services

> **[DICTADURA]**

Los Services son la única capa responsable de acceso a datos y persistencia.

Services aprobados:

```text
AuthService
UserService
PlayerService
TeamService
MatchService
InitializationService
```

Cada Service debe trabajar únicamente con la responsabilidad correspondiente a su dominio.

---

# 7. Pinia / Stores

> **[DICTADURA]**

Los Stores utilizarán Pinia y Setup Stores.

Stores aprobados:

```text
useAuthStore
useUserStore
usePlayerStore
useTeamStore
useMatchStore
```

Los Stores manejan estado compartido, estado reactivo, getters, actions y comunicación con Services.

No manejan directamente LocalStorage, persistencia ni `seedData`.

Flujo:

```text
Store
  ↓
Service
  ↓
LocalStorage
```

---

# 8. Views y Components

> **[DICTADURA]**

## 8.1 Views oficiales

```text
HomeView
LoginView
DashboardView
PlayersView
TeamsView
MatchesView
LeaderboardView
AdminUsersView
AdminPlayersView
```

Las Views utilizan Stores y Components. No acceden directamente a LocalStorage ni importan directamente `seedData`.

## 8.2 Components

Los Components representan UI reutilizable y no deben acceder a LocalStorage ni implementar persistencia.

Components aprobados:

```text
AppNavbar
DataTable
FilterSelect
StatCard
EntityFormModal
ChartPanel
```

Los datos deben recibirse mediante props o mediante el mecanismo de comunicación establecido por Vue.

---

# 9. Router, autenticación y autorización

> **[DICTADURA]**

## 9.1 Rutas oficiales

| Ruta | View | Acceso |
|---|---|---|
| `/` | HomeView | Público |
| `/login` | LoginView | Público |
| `/dashboard` | DashboardView | Autenticado |
| `/players` | PlayersView | Autenticado |
| `/teams` | TeamsView | Autenticado |
| `/matches` | MatchesView | Autenticado |
| `/leaderboard` | LeaderboardView | Autenticado |
| `/admin/users` | AdminUsersView | Administrador |
| `/admin/players` | AdminPlayersView | Administrador |

## 9.2 Router centralizado

Las rutas estarán definidas en `src/router/index.ts`.

## 9.3 Guards

La protección será centralizada mediante metadata como:

```typescript
meta: {
    requiresAuth: true
}
```

y:

```typescript
meta: {
    requiresAdmin: true
}
```

Las Views no deben duplicar los guards.

## 9.4 Autenticación

Flujo:

```text
LoginView
    ↓
useAuthStore
    ↓
AuthService
    ↓
LocalStorage
```

---

# 10. CRUD

> **[DECISIÓN DEL PROYECTO]**

Para el Entregable 1 se implementarán únicamente dos CRUD:

```text
User
Player
```

## 10.1 User

```text
AdminUsersView
      ↓
useUserStore
      ↓
UserService
      ↓
LocalStorage
```

Operaciones: Create, Read, Update, Delete.

## 10.2 Player

```text
AdminPlayersView
      ↓
usePlayerStore
      ↓
PlayerService
      ↓
LocalStorage
```

Operaciones: Create, Read, Update, Delete.

---

# 11. Datos iniciales

> **[DECISIÓN DEL PROYECTO]**

Los datos ficticios estarán en:

```text
src/data/seedData.ts
```

No serán importados directamente por Views, Components o Stores.

Flujo:

```text
Application
    ↓
InitializationService
    ↓
seedData
    ↓
LocalStorage
```

Los datos se cargarán únicamente si no existen datos previos.

---

# 12. Librerías y estilos

> **[DECISIÓN DEL PROYECTO]**

Las librerías visuales aprobadas son:

```text
Chart.js
lucide-vue-next
```

`Chart.js` se utilizará para visualización de datos, como victorias por equipo, earnings por jugador y partidas por juego.

`lucide-vue-next` se utilizará para iconos de navegación, CRUD, filtros, métricas e interacción.

No incorporar nuevas librerías visuales sin aprobación.

## 12.1 Framework de estilos

El proyecto utilizará **Tailwind CSS** como framework oficial de estilos.

Los `Views` y `Components` deben utilizar Tailwind CSS como estrategia principal para la construcción de la interfaz y mantener una estrategia de estilos consistente en todo el proyecto.

No se deben incorporar otros frameworks CSS sin aprobación previa del arquitecto.

---

# 13. TypeScript y calidad de código

> **[DICTADURA]**

Todo código nuevo debe estar correctamente tipado.

No utilizar `any` salvo justificación técnica explícita.

El proyecto utilizará ESLint para análisis estático y Prettier para formato consistente.

No desactivar reglas de ESLint arbitrariamente.

---

# 14. Reglas para IA y herramientas de desarrollo

> **[DICTADURA]**

Las herramientas de IA, incluyendo Codex, deben respetar este documento.

No pueden modificar por iniciativa propia:

- Arquitectura.
- Flujo de datos.
- Estructura de carpetas.
- Entidades.
- Relaciones.
- Stores.
- Services.
- Router.
- Dependencias principales.

Si una implementación requiere modificar una de estas decisiones, primero debe reportar el conflicto, proponer la modificación y explicar su impacto.

---

# 15. Nuevas capas y patrones

> **[DICTADURA]**

No introducir automáticamente capas o patrones arquitectónicos adicionales como:

```text
Repository
Factory
Controller
UseCase
DomainService
RepositoryFactory
```

Una nueva capa o patrón arquitectónico debe ser aprobado antes de implementarse.

---

# 16. Cambios arquitectónicos

> **[DICTADURA]**

Requieren aprobación del arquitecto los cambios que afecten:

- Modelo de dominio.
- Relaciones entre entidades.
- Flujo de datos.
- Estructura de carpetas.
- Stores.
- Services.
- Router.
- Guards.
- Dependencias principales.
- Nuevas capas.
- Nuevas entidades.

No requieren aprobación los cambios internos que mantengan la arquitectura, como correcciones de errores, textos, CSS o refactorizaciones que no cambien responsabilidades.

---

# 17. Procedimiento ante ambigüedades

> **[DICTADURA]**

Cuando una implementación no esté definida y pueda afectar la arquitectura:

1. Identificar la ambigüedad.
2. Explicar el problema.
3. Proponer una solución.
4. Esperar aprobación si la solución modifica una decisión arquitectónica.

No se deben inventar decisiones arquitectónicas silenciosamente.

---

# 18. Checklist arquitectónico

Antes de considerar terminada una funcionalidad:

- [ ] Respeta la estructura de carpetas.
- [ ] Respeta las cuatro entidades de dominio.
- [ ] Respeta las relaciones establecidas.
- [ ] Respeta `View → Store → Service → LocalStorage`.
- [ ] Ninguna View accede directamente a LocalStorage.
- [ ] Ningún Component accede directamente a LocalStorage.
- [ ] Ningún Store accede directamente a LocalStorage.
- [ ] Los Stores utilizan Pinia.
- [ ] Los Models siguen el modelo de dominio aprobado.
- [ ] Los DTOs están separados de los Models.
- [ ] Los Services manejan la persistencia.
- [ ] Los CRUD corresponden únicamente a User y Player.
- [ ] Las rutas están centralizadas.
- [ ] Los guards están centralizados.
- [ ] No existe `any` injustificado.
- [ ] No se agregaron entidades no aprobadas.
- [ ] No se agregaron capas arquitectónicas no aprobadas.
- [ ] No se agregaron dependencias principales no aprobadas.

---

# 19. Resumen

Las reglas fundamentales son:

1. **Capas:** `View → Pinia Store → Service → LocalStorage`.
2. **Persistencia:** solo los Services acceden directamente a LocalStorage.
3. **Dominio:** solo existen `User`, `Player`, `Team` y `Match`.
4. **Estado:** se gestiona mediante Pinia Stores.
5. **UI:** las Views coordinan páginas y los Components reutilizan UI.
6. **Relaciones:** las relaciones persistidas utilizan IDs mediante DTOs cuando sea necesario.
7. **CRUD:** el Entregable 1 implementa CRUD de `User` y `Player`.
8. **Arquitectura:** no se crean nuevas entidades, capas, Stores, Services o dependencias arquitectónicas sin aprobación.
9. **IA:** Codex y otras herramientas deben respetar esta arquitectura.
10. **Consistencia:** todos los integrantes deben implementar funcionalidades siguiendo la misma arquitectura.
