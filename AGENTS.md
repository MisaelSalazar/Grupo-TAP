# AGENTS.md — Reglas y convenciones del proyecto

> Este archivo es la fuente de verdad para cualquier persona o agente que trabaje en el repositorio.
> Si una regla cambia, se actualiza aquí en el mismo Pull Request que introduce el cambio.

## 1. Contexto y alcance

Proyecto de examen de admisión para **TAP Terminal, área de Desarrollo**.
Sistema de gestión con autenticación, productos, usuarios, perfiles, permisos por
sección, exportaciones PDF/Excel y bitácora de cambios.

Incluido:

- Login/logout y recuperación de contraseña con token.
- CRUD de productos, usuarios y perfiles.
- Catálogo fijo de secciones y permisos por perfil.
- Exportaciones PDF y Excel.
- Bitácora con valores anteriores y actuales.
- Swagger y despliegue local con Docker.

Fuera de alcance:

- Producción real, HTTPS, dominio propio o alta disponibilidad.
- Multiempresa o múltiples idiomas.
- CRUD del catálogo de secciones.
- Envío de correo real; en demo se usa Mailpit.
- Pagos, app móvil o integraciones externas.

## 2. Stack

| Capa | Tecnología |
|---|---|
| Backend | Laravel 11, PHP 8.2 |
| Frontend | Angular 19, TypeScript 5 |
| UI | Bootstrap 5.3, ng-bootstrap, Bootstrap Icons |
| Base de datos | MongoDB 7 |
| Auth | Laravel Sanctum con tokens en MongoDB |
| Documentación API | Swagger / OpenAPI 3 con `l5-swagger` |
| Contenedores | Docker + Docker Compose |
| CI | GitHub Actions |

Prohibido introducir Angular Material, Tailwind, jQuery, Bootstrap JS directo o bases SQL.

## 3. Protocolo de permisos

Requieren autorización explícita antes de ejecutarse:

- Crear, modificar o eliminar archivos.
- Comandos Git que cambien estado: `init`, `add`, `commit`, `branch`, `checkout`,
  `switch`, `merge`, `rebase`, `tag`, `remote`, `push`, `pull`, `fetch`, `clone`.
- Cualquier comando de Docker: `build`, `compose up/down/exec/run`, `run`, etc.
- Acceso a red: push/pull/fetch, instalación de dependencias, GitHub API, `curl`.

No requieren autorización:

- Leer archivos, listar directorios y buscar.
- Comandos Git de solo lectura: `git status`, `git diff`, `git log`, `git show`.
- Lint y tests locales que no generen artefactos versionados.
- Comandos de consulta que no modifiquen archivos, Git, Docker ni red.

Los tests, lint o builds ejecutados dentro de Docker sí requieren autorización por ser Docker.

Formato obligatorio antes de actuar:

```text
Acción propuesta: <qué se hará>
Comando: <comando exacto>
Efecto esperado: <resultado>
¿Autorizas esta acción?
```

Reglas:

- Esperar confirmación explícita: “sí”, “adelante” o “autorizado”.
- La autorización aplica solo a la acción descrita, no a las siguientes.
- Si el usuario autoriza un lote enumerado, ejecutar en orden y detenerse ante cualquier error.
- El agente puede hacer push y abrir Pull Requests **solo con permiso explícito**.
- El agente **no puede cerrar, mergear ni abandonar Pull Requests**.
- El agente no puede borrar ramas remotas ni hacer force push sin autorización.
- El usuario hace los merges manualmente. El agente espera instrucciones después de cada merge.
- Una rama por feature. No acumular cambios no relacionados en la misma rama.

## 4. Comandos canónicos

```bash
# Levantar todo desde cero
docker compose up --build -d

# Ver logs
docker compose logs -f

# Apagar sin borrar datos
docker compose down

# Borrar también volúmenes (solo con confirmación explícita)
docker compose down -v

# Backend
docker compose exec backend php artisan test
docker compose exec backend ./vendor/bin/pint --test
docker compose exec backend php artisan l5-swagger:generate

# Frontend (fuera de Docker o en CI)
cd frontend
npm ci
npm run lint
npm run test -- --watch=false --browsers=ChromeHeadless
npm run build
```

## 5. Idioma y nomenclatura

### 5.1 Regla general

- **camelCase** para variables, funciones utilitarias, propiedades, JSON, campos de Mongo,
  query params y clases CSS propias.
- **PascalCase** para clases, componentes, interfaces y archivos que exportan una clase o componente.
- **UPPER_SNAKE_CASE** para constantes y variables de entorno.
- **kebab-case** solo para rutas HTTP, clases de Bootstrap y nombres de ramas.
- Identificadores de código en inglés.
- Interfaz, mensajes, correos, PDFs, comentarios y documentación en español.
- No mezclar idiomas dentro de un identificador.
- Excepciones obligatorias del framework: claves de configuración de Laravel, variables de
  entorno, atributos HTML, headers HTTP y utilidades de Bootstrap conservan su formato.

### 5.2 Tabla de convenciones

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases PHP/TS | PascalCase, singular | `ProductController`, `ProductService` |
| Componentes Angular | PascalCase, igual al archivo | `PrimaryButton` en `PrimaryButton.ts` |
| Funciones de componente | PascalCase, igual al archivo | `PrimaryButtonFunction` |
| Funciones utilitarias | camelCase, igual al archivo | `formatPrice` |
| Métodos | camelCase, verbo primero | `generateNextCode()`, `loadProducts()` |
| Variables | camelCase descriptivo | `$priceCents`, `isLoading` |
| Booleanos | prefijo `is`, `has`, `can`, `should` | `$hasProfiles`, `canDelete` |
| Colecciones | plural | `$products`, `products` |
| Constantes | UPPER_SNAKE_CASE | `MAX_PRICE_CENTS` |
| Campos Mongo/JSON | camelCase | `priceCents`, `createdAt` |
| Query params | camelCase | `perPage`, `sortBy`, `sortDir` |
| Rutas HTTP | kebab-case, sustantivo plural | `/api/audit-logs` |
| Archivos de componente | PascalCase + extensión | `ProductList.ts`, `ProductList.html` |
| Archivos utilitarios | camelCase + extensión | `formatPrice.ts` |
| Selectores Angular | prefijo `tap-` + kebab-case | `tap-product-list` |
| Clases CSS propias | prefijo `tap` + camelCase/BEM | `.tapProductCard__price` |
| Variables de entorno | UPPER_SNAKE_CASE | `MONGO_DB_DATABASE` |
| Ramas | tipo/scope-descripción | `feature/products-crud` |
| Commits | Conventional Commits en inglés | `feat(products): add PDF export` |
| Tests PHP | snake_case descriptivo | `test_create_product_requires_name` |
| Tests TS | frase con `should` | `should redirect to login` |

### 5.3 Glosario React → Angular

Cuando el usuario use términos de React, se adaptan así:

| React | Angular 19 |
|---|---|
| Componente | Clase con `@Component`, template HTML y estilos SCSS |
| Props | `input()` para entradas y `output()` para eventos |
| Estado | `signal()` |
| Estado derivado | `computed()` |
| Efecto | `effect()` o `afterNextRender()`; evitar efectos innecesarios |
| Context | Servicio `providedIn: 'root'` o `InjectionToken` |
| Hook personalizado | Función en `...Function.ts` o servicio |
| `children` | `<ng-content>` |
| Render condicional | `@if` |
| Listas | `@for` con `track` |
| `className` | `class` |
| `style` | `style` o SCSS del componente |
| React Router | Angular Router |
| Axios / fetch | `HttpClient` |
| Redux / Zustand | Signals + servicios |
| Error boundary | Interceptor global + `ErrorHandler` |
| Portal / modal | ng-bootstrap `NgbModal` |
| Lazy load | `loadComponent` en rutas |

### 5.4 Estructura de componentes

Cada componente vive en su propio directorio con el mismo nombre:

```text
src/app/shared/components/PrimaryButton/
├── PrimaryButton.ts
├── PrimaryButton.html
├── PrimaryButton.scss
├── PrimaryButtonFunction.ts
└── PrimaryButton.spec.ts
```

Responsabilidades:

- `PrimaryButton.ts`: clase del componente, decorador, inputs/outputs, template y estilos.
  Sin lógica de negocio pesada.
- `PrimaryButton.html`: maquetado y bindings.
- `PrimaryButton.scss`: estilos propios; Bootstrap primero.
- `PrimaryButtonFunction.ts`: función `PrimaryButtonFunction` con estado, computed y handlers.
  Sin decoradores de Angular y sin llamadas directas a la API.
- `PrimaryButton.spec.ts`: pruebas del componente y su función.

Ejemplo de contrato:

```ts
// PrimaryButton.ts
@Component({
  selector: 'tap-primary-button',
  templateUrl: './PrimaryButton.html',
  styleUrl: './PrimaryButton.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class PrimaryButton {
  readonly label = input.required<string>();
  readonly variant = input<PrimaryButtonVariant>('primary');
  readonly pressed = output<void>();

  protected readonly view = PrimaryButtonFunction({
    label: this.label,
    variant: this.variant,
    pressed: this.pressed,
  });
}
```

```ts
// PrimaryButtonFunction.ts
export function PrimaryButtonFunction(options: {
  label: Signal<string>;
  variant: Signal<PrimaryButtonVariant>;
  pressed: OutputEmitterRef<void>;
}) {
  const classes = computed(
    () => `tapPrimaryButton tapPrimaryButton--${options.variant()}`,
  );

  const handleClick = (): void => options.pressed.emit();

  return { classes, handleClick };
}
```

Estructura de una feature:

```text
src/app/features/Products/
├── components/
│   ├── ProductList/
│   │   ├── ProductList.ts
│   │   ├── ProductList.html
│   │   ├── ProductList.scss
│   │   └── ProductListFunction.ts
│   ├── ProductForm/
│   └── ProductDetail/
├── services/
│   └── ProductService.ts
└── models/
    └── Product.ts
```

Reglas:

- Carpetas de agrupación en minúsculas: `features`, `components`, `services`, `models`, `shared`, `core`.
- Carpetas de unidad en PascalCase: `PrimaryButton`, `ProductList`, `Products`.
- El nombre del archivo coincide exactamente con la clase o función exportada.
- No usar sufijos `.component.ts` ni `.service.ts`; el tipo se deduce por la carpeta.
- Tests con sufijo `.spec.ts`.
- Guards e interceptores funcionales: `authGuard.ts`, `sectionGuard.ts`, `authInterceptor.ts`.

### 5.5 Backend PHP

- PSR-12 con Laravel Pint.
- `declare(strict_types=1);` en archivos nuevos de `app/`, `routes/`, `database/` y `tests/`.
- Tipar parámetros y retornos.
- Usar constructor property promotion e inyección de dependencias.
- Clases: `ProductController`, `StoreProductRequest`, `UpdateProductRequest`,
  `ProductResource`, `ProductObserver`, `CodeGeneratorService`, `AuditLoggerService`.
- Métodos de controlador: `index`, `store`, `show`, `update`, `destroy`, `exportPdf`, `exportExcel`.
- Evitar `$data`, `$aux`, `$temp`, `$x`, `$foo`.
- Preferir `$validated`, `$product`, `$products`, `$sectionCodes`, `$priceCents`.
- No usar `$request->all()`; usar `$request->validated()`.
- No poner lógica de negocio en controladores, rutas ni modelos.
- FormRequests para validación, Resources para respuestas, Services para lógica reutilizable.
- Observers registrados con `#[ObservedBy([...])]`.
- No usar repositorios genéricos ni abstracciones prematuras.

Los modelos de MongoDB deben sobrescribir los timestamps de Laravel:

```php
public const CREATED_AT = 'createdAt';
public const UPDATED_AT = 'updatedAt';
```

### 5.6 MongoDB

- Colecciones en camelCase y plural: `users`, `profiles`, `products`, `auditLogs`,
  `passwordResetTokens`, `personalAccessTokens`, `sequences`.
- Campos en camelCase: `priceCents`, `photoPath`, `sectionCodes`, `profileIds`, `createdAt`.
- IDs como `ObjectId`; la API los expone como `id` string, nunca como `_id`.
- Índices con nombre camelCase: `uniqProductsCode`, `idxAuditLogsEntityCreatedAt`.
- Los índices se crean con `php artisan db:indexes`, comando idempotente. No hay migraciones SQL.
- No hay borrado lógico: se elimina y la bitácora conserva el snapshot.
- No usar transacciones multi-documento; MongoDB standalone no las soporta.
- La colección de Sanctum se configura como `personalAccessTokens`.

### 5.7 API JSON

- JSON en **camelCase**, igual que Mongo. No mezclar formatos.
- Fechas ISO 8601 UTC: `"createdAt": "2025-03-12T18:30:00Z"`.
- Precio como entero en centavos: `"priceCents": 12999`.
- IDs como string: `"id": "65f1..."`.
- Foto de perfil: `"photoUrl": "/storage/users/..."`.
- Perfiles: `"profileIds": ["..."]`.
- Secciones: `"sectionCodes": ["products", "users"]`.
- Paginación:

```json
{
  "data": [],
  "meta": {
    "currentPage": 1,
    "perPage": 10,
    "total": 0,
    "lastPage": 1
  }
}
```

- Error de validación:

```json
{
  "message": "Los datos enviados no son válidos.",
  "errors": {
    "name": ["El nombre es obligatorio."]
  }
}
```

- Códigos HTTP: 200, 201, 204, 401, 403, 404, 409, 422, 429, 500.
- Parámetros de listado: `search`, `page`, `perPage`, `sortBy`, `sortDir`.
- `perPage` por defecto 10, máximo 100.
- Whitelist estricta para `sortBy` y `sortDir`.
- Rutas en plural y kebab-case: `/api/products`, `/api/users`, `/api/profiles`, `/api/audit-logs`.
- Acciones especiales como subruta: `/api/products/export/pdf`, `/api/products/export/excel`.
- El precio se envía y recibe como `priceCents`; el frontend convierte el valor decimal del formulario.

### 5.8 Frontend Angular

- Angular 19 standalone; sin NgModules nuevos.
- `ChangeDetectionStrategy.OnPush`.
- `inject()` en lugar de inyección por constructor.
- Estado con signals; derivados con `computed`; `effect` solo para efectos reales.
- Observables con sufijo `$`: `products$`, `profile$`.
- `HttpClient`; búsquedas con debounce de 300 ms y `switchMap`.
- Suscripciones limpias con `takeUntilDestroyed` o `async` pipe.
- Formularios reactivos tipados.
- Guards e interceptores funcionales.
- Sin `any`, sin `@ts-ignore`.
- Interfaces sin prefijo `I`: `Product`, `User`, `Profile`, `AuditLog`, `PaginatedResponse<T>`.
- Templates con `@if`, `@for` y `@switch`; no `*ngIf` ni `*ngFor` en código nuevo.
- Fechas con locale `es-MX` y formato `dd/MM/yyyy HH:mm`, en `America/Mexico_City`.
- Precios con `DecimalPipe` a 2 decimales.
- Nada de `alert`, `confirm` ni `prompt`; usar toasts y modales de ng-bootstrap.
- Notificaciones centralizadas en `NotificationService`.
- Componentes de página en `features/`; reutilizables en `shared/` solo si se usan dos o más veces.
- Lazy loading por ruta y títulos de página.

### 5.9 Bootstrap y estilos

- Bootstrap 5.3 para grid, utilidades y componentes visuales.
- ng-bootstrap para modal, offcanvas, dropdown, pagination y tooltip. Sin jQuery.
- Bootstrap Icons para iconografía.
- Preferir utilidades de Bootstrap antes que CSS propio.
- SCSS con variables y tokens del tema TAP; no dejar el look por defecto de Bootstrap.
- Clases propias con prefijo `tap` y camelCase: `.tapProductCard`, `.tapProductTable`.
- Evitar `!important`, estilos inline y selectores demasiado profundos.
- Mobile-first; sidebar como offcanvas en pantallas pequeñas.
- Formularios con `label`, `aria-describedby`, `invalid-feedback` y errores visibles.
- Tablas responsivas y estados de carga, vacío y error.
- Mantener contraste y navegación por teclado.

## 6. Arquitectura y responsabilidades

- Controlador delgado: valida, delega y responde.
- FormRequest: validación y mensajes en español.
- Service: reglas de negocio, códigos, auditoría, correos y exportaciones.
- Resource: contrato JSON explícito en camelCase.
- Observer: bitácora de productos, usuarios y perfiles.
- Componente Angular: orquesta la UI y delega en `...Function.ts` y servicios.
- Servicio Angular: llamadas HTTP y estado compartido.
- Modelo TypeScript: contrato de la API.
- No duplicar reglas de negocio en el frontend; el backend siempre valida.
- Ocultar un botón no es seguridad: el endpoint debe validar permisos.

## 7. Reglas de negocio

- Códigos autogenerados, únicos e irrepetibles: `PROD-000001`, `USR-000001`, `PRF-000001`.
- Generación atómica con la colección `sequences`.
- Precio: mínimo 1 centavo, máximo 99999 centavos (999.99).
- Fecha de creación automática; el usuario no la captura.
- Usuario: email único normalizado a minúsculas, foto obligatoria al crear, teléfono opcional E.164.
- Perfil: nombre único, al menos una sección, secciones solo del catálogo fijo.
- No eliminar un perfil asignado a usuarios; responder 409.
- No permitir que el administrador se elimine a sí mismo.
- Secciones fijas: `products`, `users`, `profiles`, `audit`.
- Bitácora obligatoria en creación, edición y eliminación de productos, usuarios y perfiles.
- La bitácora es inmutable: sin endpoints de edición ni borrado.

## 8. Seguridad

- Contraseñas con bcrypt coste 12 o Argon2id validado en Docker. Nunca MD5/SHA.
- Tokens de Sanctum y de recuperación guardados hasheados.
- Token de recuperación: 60 minutos, un solo uso y revocación de sesiones al cambiar contraseña.
- Rate limit: login 5/min, recuperación 3/min, API general 60/min.
- Respuesta genérica en “olvidé contraseña” para no revelar si el correo existe.
- Archivos: jpg/png/webp, máximo 2 MB, nombre aleatorio, sin ejecutables.
- Asignación masiva explícita con `$fillable`.
- Nunca registrar contraseñas, tokens, fotos binarias ni datos personales innecesarios.
- La bitácora excluye `password`, `rememberToken` y `tokenHash`.
- CORS restringido; en Docker todo comparte origen.
- Secretos solo en `.env`; `.env` nunca se versiona.
- Credenciales demo del README solo para el entorno de evaluación.

## 9. Git

### 9.1 Ramas

- `main`: producción. Solo recibe merges desde `dev` o `hot-fix/*`.
- `dev`: desarrollo e integración. Recibe features, fixes y refactors.
- `feature/<scope>-<descripcion>`: nueva funcionalidad. Sale de `dev`.
- `fix/<scope>-<descripcion>`: corrección no urgente. Sale de `dev`.
- `refactor/<scope>-<descripcion>`: cambio interno sin nueva funcionalidad. Sale de `dev`.
- `hot-fix/<scope>-<descripcion>`: solo emergencias de producción. Sale de `main`.

Flujo:

```text
feature/*, fix/*, refactor/* ──PR──> dev ──PR──> main
hot-fix/* ──PR──> main ──sincronizar──> dev
```

Reglas:

- No hacer commits directos a `main` ni a `dev`.
- Solo `hot-fix/*` puede partir de `main`, y solo en casos extremos.
- No se crean tipos adicionales de rama por ahora. Documentación, CI o tooling
  se integran en una rama `feature/*` o `refactor/*` según corresponda.
- Nombres en inglés, minúsculas, kebab-case, máximo 50 caracteres.
- Una rama por feature; mergear antes de empezar la siguiente para evitar ramas gigantes.
- Rebase sobre la rama base antes de abrir el PR.
- Eliminar la rama local después del merge.
- No force push ni reescritura de historial.
- Tag de entrega: `v1.0.0` sobre `main`, con autorización.

### 9.2 Commits

Conventional Commits en inglés, imperativo, máximo 72 caracteres:

```text
feat(products): add PDF and Excel exports
fix(auth): reject expired reset tokens
docs(api): document endpoints with Swagger
refactor(auth): extract token validation
chore(docker): add one-command local stack
```

Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

- Un commit = un cambio lógico.
- El cuerpo explica el porqué y el impacto.
- No dejar `WIP`, `dd()`, `dump()`, `console.log()` ni código comentado.
- No mezclar refactors masivos con cambios funcionales.
- Mostrar el resumen del cambio y pedir permiso antes de cada commit.

### 9.3 Pull Requests

- Un PR por rama y por funcionalidad.
- Base: `dev`, excepto `hot-fix/*` que va a `main`.
- Título con formato Conventional Commits.
- Descripción con qué cambia, por qué, cómo probarlo y capturas si hay UI.
- CI debe estar en verde.
- El agente puede hacer push y abrir el PR con autorización.
- El agente no puede cerrar, mergear ni abandonar PRs.
- El usuario hace el merge manualmente.
- Después del merge, el agente espera instrucciones para actualizar ramas locales.
- Merge con squash y borrar la rama.
- Self-review obligatorio si no hay revisor.

### 9.4 Nunca versionar

`.env`, `vendor/`, `node_modules/`, `dist/`, `.angular/`, logs, uploads de usuarios,
base de datos, secretos, archivos temporales y el PDF original del examen salvo indicación explícita.

## 10. Pruebas y calidad

- Backend con PHPUnit; feature tests por endpoint y unitarios para servicios.
- Base de datos de prueba separada (`tapTerminalTest`); limpiar colecciones en `setUp`.
- Usar `Mail::fake()`, `Storage::fake()` y factories; sin llamadas externas reales.
- Frontend con Jasmine/Karma; servicios, guards, interceptores y flujos críticos.
- Cubrir autenticación, permisos, validaciones, CRUD, exportaciones y bitácora.
- Antes de terminar una tarea:

```bash
docker compose exec backend ./vendor/bin/pint --test
docker compose exec backend php artisan test
docker compose exec backend php artisan l5-swagger:generate
cd frontend && npm run lint && npm run build
```

- CI obligatorio: backend, frontend y build de Docker.
- No se acepta un cambio con tests rojos, lint rojo o Swagger inválido.

## 11. Swagger

- `l5-swagger` + atributos PHP 8 de OpenAPI 3.
- UI en `/api/documentation`.
- Cada ruta debe tener: resumen, tag, seguridad, parámetros, request body, respuestas y ejemplos.
- Esquema de seguridad `bearerAuth`.
- Tags: `Auth`, `Productos`, `Usuarios`, `Perfiles`, `Secciones`, `Bitácora`, `Exportaciones`.
- Descripciones en español; campos en camelCase.
- Actualizar Swagger en el mismo PR que cambia el contrato.
- `php artisan l5-swagger:generate` debe ejecutarse sin errores en CI.
- `docs/openapi.json` se genera para la entrega; la fuente de verdad son los atributos del código.

## 12. Docker

- Un solo comando: `docker compose up --build`.
- Sin pasos manuales: sin copiar `.env`, sin instalar dependencias en el host.
- El entrypoint espera a MongoDB, crea índices, ejecuta seeders idempotentes y arranca.
- Seeders idempotentes con datos demo y credenciales documentadas.
- Healthchecks para MongoDB y backend.
- Volúmenes nombrados para datos y fotos.
- Imágenes con versión fija; evitar `latest`.
- Puertos: app `8080`, Mongo Express `8081`, Mailpit `8025`, MongoDB `27017`.
- `.env.docker` versionado solo con valores de demo, nunca secretos reales.
- Validar desde un clon limpio antes de entregar.

## 13. Documentación

- README en español con descripción, stack, arquitectura, modelo de datos, un comando de
  arranque, URLs, credenciales demo, estructura, decisiones, pruebas, CI y solución de problemas.
- Enlazar Swagger desde el README.
- Comentarios solo cuando aporten contexto; no repetir el código.
- Documentar decisiones no obvias: precio en centavos, token hasheado, secciones fijas, bitácora.
- Mantener actualizado `.env.example` cuando cambie una variable.

## 14. Definition of Done

Un cambio está terminado cuando:

- [ ] Cumple el criterio funcional y los permisos se validan en backend.
- [ ] Tiene validaciones de servidor y de cliente.
- [ ] Genera bitácora si modifica datos.
- [ ] Tiene pruebas o se actualizaron las existentes.
- [ ] Pint, ESLint, tests y build pasan.
- [ ] Swagger está actualizado y genera sin errores.
- [ ] Funciona con `docker compose up --build` desde un clon limpio.
- [ ] README o documentación actualizada si cambió el comportamiento.
- [ ] Sin secretos, logs de depuración ni código muerto.
- [ ] Commit con formato y rama lista para integrar.
- [ ] Interfaz revisada en desktop y móvil, con estados de carga/error/vacío.

## 15. Reglas para agentes de IA

- Leer este archivo y el README antes de modificar código.
- Respetar el protocolo de permisos de la sección 3.
- Respetar las fases y el alcance; no ampliar sin preguntar.
- Preferir cambios pequeños y verificables.
- No agregar dependencias sin justificar y validar compatibilidad.
- No modificar `vendor/`, `node_modules/`, `dist/` ni archivos generados.
- No borrar datos, volúmenes ni archivos del usuario sin confirmación.
- No hacer commit de secretos, `.env`, uploads ni del PDF del examen.
- No hacer push, force push ni reescribir historial sin autorización.
- No cerrar ni mergear Pull Requests.
- Actualizar Swagger, tipos del frontend y documentación cuando cambie la API.
- Ejecutar las verificaciones de la sección 10 antes de reportar una tarea como terminada.
- Si hay ambigüedad, preguntar antes de inventar reglas de negocio.
- Mantener el idioma y el estilo del código existente.
