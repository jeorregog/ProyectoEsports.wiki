# Reglas de programación

Estas reglas establecen las convenciones técnicas y arquitectónicas que deben seguir todos los integrantes del proyecto ProyectoEsports. Su objetivo es mantener una implementación uniforme, separar responsabilidades y facilitar el mantenimiento del sistema.

## 1. Principios generales

- Todo código nuevo debe respetar la arquitectura aprobada por el equipo.
- Se deben aplicar principios de código limpio, DRY y ETC.
- Las responsabilidades deben mantenerse separadas entre las diferentes capas.
- No se deben introducir nuevas capas, patrones o estructuras arquitectónicas sin aprobación del arquitecto.
- En caso de conflicto entre una recomendación externa y una decisión arquitectónica del proyecto, prevalece la arquitectura aprobada.

## 2. Arquitectura y flujo de datos

El flujo obligatorio de acceso y modificación de datos es:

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

### Prohibiciones

- Una View no puede acceder directamente a LocalStorage.
- Un Component no puede acceder directamente a LocalStorage.
- Un Store no puede acceder directamente a LocalStorage.
- Una View no puede llamar directamente a un Service.

La persistencia debe permanecer encapsulada en Services para permitir que posteriormente LocalStorage pueda sustituirse por una API sin modificar masivamente las Views.

## 3. Reglas para Models

Los Models representan las entidades del dominio.

El dominio del proyecto está compuesto exclusivamente por:

```text
User
Player
Team
Match
```

No se deben crear nuevas entidades de dominio sin aprobación del arquitecto.

Los Models:

- deben utilizar atributos privados;
- deben utilizar getters y setters para acceder a sus atributos cuando corresponda;
- deben representar únicamente conceptos del dominio;
- no deben contener lógica de persistencia.

### Relaciones del dominio

```text
Player → Team
Team → Player[]
```

Un jugador pertenece a un único equipo y no se implementará historial de equipos en este entregable.

`Team` no tendrá una colección `matches`. Las partidas mantienen `team1`, `team2` y `winner`, donde `winner` debe corresponder a uno de los dos equipos participantes.

## 4. Reglas para Services

Los Services son la única capa responsable del acceso a datos y la persistencia.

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

Los Services son los únicos componentes autorizados para acceder directamente a LocalStorage.

## 5. Reglas para DTOs y persistencia

Las relaciones entre entidades se persistirán mediante IDs cuando sea necesario para evitar ciclos en JSON.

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

La reconstrucción de los objetos seguirá:

```text
LocalStorage
    ↓
Storage DTO
    ↓
Service
    ↓
Domain Model
```

La conversión es responsabilidad de los Services.

## 6. Reglas para Pinia Stores

Los Stores deben utilizar Pinia mediante Setup Stores.

Stores aprobados:

```text
useAuthStore
useUserStore
usePlayerStore
useTeamStore
useMatchStore
```

Los Stores manejan:

- estado compartido;
- estado reactivo;
- getters;
- actions;
- comunicación con Services.

Los Stores no pueden manejar directamente LocalStorage, persistencia ni `seedData`.

## 7. Reglas para Views

Las Views representan las páginas de la aplicación y deben estar implementadas como Single File Components.

Views oficiales:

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

Las Views deben utilizar Stores y Components.

Las Views no deben:

- acceder directamente a LocalStorage;
- importar directamente `seedData`;
- llamar directamente a Services;
- duplicar la lógica de autenticación o autorización que corresponde al Router.

## 8. Reglas para Components

Los Components representan elementos de UI reutilizables y no deben manejar persistencia.

Components aprobados:

```text
AppNavbar
DataTable
FilterSelect
StatCard
EntityFormModal
ChartPanel
```

Los datos deben recibirse mediante props o mediante los mecanismos de comunicación establecidos por Vue.

Un Component no puede acceder directamente a LocalStorage.

## 9. Reglas para Router y autenticación

Todas las rutas deben estar centralizadas en:

```text
src/router/index.ts
```

Rutas oficiales:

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

La protección de rutas se realiza mediante metadata y guards centralizados. Las Views no deben duplicar esta lógica.

La autenticación sigue:

```text
LoginView
    ↓
useAuthStore
    ↓
AuthService
    ↓
LocalStorage
```

## 10. Reglas para CRUD

Para el Entregable 1 se implementan únicamente dos CRUD:

```text
User
Player
```

### User

```text
AdminUsersView
      ↓
useUserStore
      ↓
UserService
      ↓
LocalStorage
```

### Player

```text
AdminPlayersView
      ↓
usePlayerStore
      ↓
PlayerService
      ↓
LocalStorage
```

Las operaciones implementadas son Create, Read, Update y Delete.

## 11. Reglas para datos iniciales

Los datos ficticios iniciales se encuentran en:

```text
src/data/seedData.ts
```

No deben ser importados directamente por Views, Components o Stores.

La inicialización sigue:

```text
Application
    ↓
InitializationService
    ↓
seedData
    ↓
LocalStorage
```

Los datos se cargan únicamente cuando no existen datos previos.

## 12. Librerías y estilos

Las librerías visuales aprobadas son:

```text
Chart.js
lucide-vue-next
```

`Chart.js` se utiliza para las visualizaciones de datos y `lucide-vue-next` para los elementos gráficos e iconos de la interfaz. No se deben incorporar nuevas librerías visuales sin aprobación.

Tailwind CSS es el framework oficial de estilos del proyecto. No se deben incorporar otros frameworks CSS sin aprobación previa.

## 13. TypeScript y calidad de código

- Todo código nuevo debe estar correctamente tipado.
- No utilizar `any` salvo justificación técnica explícita.
- ESLint se utiliza para análisis estático.
- Prettier se utiliza para mantener un formato consistente.
- No se deben desactivar reglas de ESLint arbitrariamente.

## 14. Cambios arquitectónicos

Requieren aprobación del arquitecto los cambios que afecten:

- modelo de dominio;
- relaciones entre entidades;
- flujo de datos;
- estructura de carpetas;
- Stores;
- Services;
- Router;
- Guards;
- dependencias principales;
- nuevas capas;
- nuevas entidades.

No requieren aprobación los cambios internos que mantengan la arquitectura, como correcciones de errores, textos, CSS o refactorizaciones que no cambien responsabilidades.

## 15. Reglas para IA y herramientas de desarrollo

Las herramientas de IA, incluyendo Codex, deben respetar las reglas arquitectónicas del proyecto.

No pueden modificar por iniciativa propia:

- arquitectura;
- flujo de datos;
- estructura de carpetas;
- entidades;
- relaciones;
- Stores;
- Services;
- Router;
- dependencias principales.

Cuando una implementación requiera cambiar una decisión arquitectónica, primero debe reportar el conflicto y proponer la modificación para aprobación.

## 16. Procedimiento ante ambigüedades

Cuando una implementación no esté definida y pueda afectar la arquitectura:

1. Identificar la ambigüedad.
2. Explicar el problema.
3. Proponer una solución.
4. Esperar aprobación si la solución modifica una decisión arquitectónica.

No se deben inventar decisiones arquitectónicas silenciosamente.

## 17. Revisión antes de integrar cambios

Antes de considerar terminada una funcionalidad se debe comprobar:

- Respeta la estructura de carpetas.
- Respeta las entidades y relaciones aprobadas.
- Respeta `View → Store → Service → LocalStorage`.
- Ninguna View, Component o Store accede directamente a LocalStorage.
- Los DTOs están separados de los Models.
- Los Services manejan la persistencia.
- Las rutas y guards están centralizados.
- No existen entidades, capas o dependencias no aprobadas.
- No existe `any` injustificado.

## Resumen

Las reglas fundamentales del proyecto son:

1. **Capas:** `View → Pinia Store → Service → LocalStorage`.
2. **Persistencia:** solo los Services acceden directamente a LocalStorage.
3. **Dominio:** `User`, `Player`, `Team` y `Match`.
4. **Estado:** Pinia Stores.
5. **UI:** Views y Components mantienen separadas sus responsabilidades.
6. **CRUD:** únicamente `User` y `Player` para este entregable.
7. **Router:** rutas y guards centralizados.
8. **Calidad:** TypeScript, ESLint, Prettier, DRY y ETC.
9. **Arquitectura:** no se crean nuevas entidades, capas o decisiones estructurales sin aprobación.
10. **Consistencia:** todos los integrantes deben implementar siguiendo estas reglas.
