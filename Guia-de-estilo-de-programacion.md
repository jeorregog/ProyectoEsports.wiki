# Guía de estilo de programación

## 1. Propósito

El proyecto utiliza herramientas de análisis estático y formateo automático para mantener un código consistente, legible y libre de errores comunes.

Las principales herramientas utilizadas son:

- ESLint: análisis estático del código y detección de problemas.
- Prettier: formateo automático del código.
- TypeScript: tipado estático y verificación de tipos.

Las reglas configuradas en estas herramientas deben respetarse durante el desarrollo del proyecto.

---

## 2. ESLint

ESLint se utiliza para analizar el código fuente y detectar errores y problemas de estilo.

El proyecto utiliza:

- ESLint con las reglas recomendadas de JavaScript.
- `typescript-eslint` con sus reglas recomendadas para TypeScript.
- `eslint-plugin-vue` con sus reglas recomendadas para Vue.
- `eslint-config-prettier` para evitar conflictos entre ESLint y Prettier.

ESLint analiza principalmente los archivos `.ts` y `.vue`.

### Reglas importantes

No se permite utilizar `any` explícitamente.

La regla:

```text
@typescript-eslint/no-explicit-any
```

está configurada como `error`.

Por lo tanto, debe utilizarse un tipo apropiado en lugar de `any`.

Ejemplo no permitido:

```ts
const data: any = ...
```

Ejemplo recomendado:

```ts
const data: Player = ...
```

También se aplican las reglas recomendadas de JavaScript, TypeScript y Vue.

---

## 3. Prettier

Prettier se utiliza para mantener un formato uniforme en todo el proyecto.

La configuración utilizada es:

```json
{
  "singleQuote": true,
  "semi": false,
  "trailingComma": "all",
  "printWidth": 100
}
```

Esto significa:

### Comillas simples

Se utilizan comillas simples para strings.

```ts
const name = 'Player'
```

### Sin punto y coma

No se utilizan `;` al final de las instrucciones.

```ts
const name = 'Player'
const team = 'Team'
```

### Comas finales

Se utilizan comas finales cuando el formato de Prettier las requiere.

```ts
const player = {
  name: 'Juan',
  nickname: 'Player',
}
```

### Ancho máximo de línea

El ancho de línea configurado es de **100 caracteres**.

Cuando una expresión supera este límite, Prettier puede dividirla automáticamente en varias líneas.

---

## 4. TypeScript

El proyecto utiliza TypeScript con comprobación estricta de tipos.

La configuración incluye:

```text
strict: true
```

Por lo tanto, el código debe estar correctamente tipado y no se deben ocultar errores mediante tipos genéricos como `any`.

También se encuentran activadas las siguientes comprobaciones:

- `noUnusedLocals`: no se permiten variables o declaraciones locales sin utilizar.
- `noUnusedParameters`: no se permiten parámetros sin utilizar.
- `noFallthroughCasesInSwitch`: evita el paso accidental entre casos de un `switch`.
- `noUncheckedIndexedAccess`: obliga a considerar la posibilidad de que un acceso mediante índice no encuentre un elemento.
- `exactOptionalPropertyTypes`: distingue entre una propiedad opcional ausente y una propiedad cuyo valor sea `undefined`.

Además, el proyecto utiliza:

```text
target: ES2022
module: ESNext
```

y trabaja con módulos ES.

---

## 5. Convenciones generales

El código debe mantenerse consistente con las herramientas configuradas en el proyecto.

Se deben cumplir las siguientes reglas:

1. Utilizar TypeScript para el código correspondiente.
2. Evitar `any` y utilizar tipos específicos.
3. Mantener las variables, parámetros y declaraciones realmente utilizadas.
4. Mantener el código compatible con las reglas de ESLint.
5. Aplicar el formato definido por Prettier.
6. Mantener el ancho de línea establecido en 100 caracteres.
7. Utilizar comillas simples.
8. No utilizar punto y coma al final de las instrucciones.
9. Mantener el tipado estricto de TypeScript.
10. No desactivar reglas de ESLint o TypeScript para solucionar errores sin una justificación y aprobación previa del arquitecto.

---

## 6. Archivos excluidos del análisis

ESLint ignora los siguientes directorios:

```text
dist/
node_modules/
coverage/
```

Estos directorios no forman parte del análisis normal del código fuente.

---

## 7. Aplicación durante el desarrollo

Antes de considerar una funcionalidad terminada, el código debe cumplir con las verificaciones configuradas en el proyecto.

Las comprobaciones utilizadas actualmente son:

```powershell
npm run type-check
npm run lint
npm run build
```

Estas verificaciones permiten comprobar, respectivamente:

- errores de tipado de TypeScript;
- errores detectados por ESLint;
- errores durante la construcción de la aplicación.

El código que presente errores en estas verificaciones debe corregirse antes de integrarse al proyecto.

---

## 8. Relación con las reglas arquitectónicas

Esta guía define principalmente aspectos de estilo, tipado y calidad del código.

Las reglas relacionadas con la arquitectura del proyecto, separación de responsabilidades, uso de Services, Stores, Views, Components, LocalStorage, CRUD, rutas y demás decisiones estructurales se encuentran en:

**[Reglas de programación](Reglas-de-programación)**

Las reglas arquitectónicas tienen prioridad sobre convenciones generales de desarrollo que entren en conflicto con ellas.
