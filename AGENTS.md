# AGENTS.md

Manual global para cualquier agente que implemente, depure, refactorice, documente o cambie arquitectura, seguridad, tooling o integraciones en este repositorio.

`AGENTS.md` dice **cómo trabajar**. `docs/` dice **qué sabe el proyecto**. El código dice **qué hace hoy**. No copies `docs/` aquí. No uses este archivo como changelog.

> Before implementing, modifying, deleting, refactoring, or debugging functionality, the agent must inspect the relevant documentation inside `docs/` and the current implementation before making assumptions.

> Code, documentation and agent instructions must evolve together when a change affects them.

> Before changing code, understand the relevant documentation and current implementation. Before finishing a significant change, ensure that all affected documentation is synchronized with the actual implementation.

## Qué es este repositorio

Portfolio estático de una sola página. Vite 6, React 19, Tailwind CSS 4, GSAP. Contenido en español. Deploy documentado en `docs/CONTENIDO-COMPLETO-PORTFOLIO.md` como Netlify (`https://bryanvivancos.netlify.app/`). No hay `netlify.toml` en el repo: no inventes config de deploy.

Entrada: `index.html` → `src/main.jsx` → `src/pages/App.jsx`.

No existen hoy, y no deben inventarse:

- `app/`, router, API routes, backend, base de datos, Supabase, migraciones, RLS, RPC
- autenticación, pagos, webhooks, variables de entorno de producto, tests, script de typecheck

Si el usuario pide una de esas capacidades, créala solo cuando lo pida, con documentación nueva, y actualiza este archivo si aparece una convención global nueva.

## Workflow obligatorio

```text
User Request
     ↓
Understand Request
     ↓
Inspect Repository
     ↓
Discover Relevant docs/
     ↓
Read Relevant Documentation
     ↓
Inspect Current Implementation
     ↓
Compare Documentation vs Reality
     ↓
Identify Dependencies
     ↓
Plan
     ↓
Implement the smallest safe change
     ↓
Validate with real scripts
     ↓
Update every affected document
     ↓
Evaluate AGENTS.md
     ↓
Final Review
```

Haz el cambio más pequeño que cumpla el pedido. No refactorices, no muevas carpetas, no cambies dependencias, contratos visuales ni arquitectura si el pedido no lo exige.

## Cómo encontrar documentación

No leas todo `docs/` en cada tarea. `docs/` no tiene subcarpetas. Empieza por el área pedida y abre solo lo que esa área toque.

```text
docs/*.md
   ↓
área afectada (layout, color, copy, sección)
   ↓
documento relacionado
   ↓
referencias a archivos de src/
   ↓
otro doc solo si el primero no alcanza
```

Mapa de lectura por tipo de cambio:

| Cambio | Leer primero | Luego el código |
|---|---|---|
| Orden de secciones, fondos, glow, carruseles | `docs/ui-updates.md` | `src/pages/App.jsx`, el componente de la sección, `src/styles/App.css` |
| Tokens de color, `@theme`, clases semánticas | `docs/color-system-refactoring.md`, `docs/VERIFICAR-CAMBIOS.md` | `src/styles/App.css`, clases del componente |
| Copy, SEO, links personales, clientes, proyectos | `docs/CONTENIDO-COMPLETO-PORTFOLIO.md` | `index.html`, `src/CONTANTS.js`, data dentro del componente |
| Historia de un rediseño | `docs/REDISENO-COMPLETO.md` | implementación actual; este doc puede estar viejo |
| Dependencias, audit, overrides | `docs/dependencias-seguridad.md` | `package.json` (`pnpm.overrides`), `pnpm-lock.yaml` |

Sigue referencias entre docs cuando hagan falta. Trátalos como una red: un cambio de sección puede tocar layout (`ui-updates.md`) y copy (`CONTENIDO-COMPLETO-PORTFOLIO.md`) a la vez.

## Jerarquía de verdad

1. Instrucción explícita del usuario en el turno actual
2. Código y comportamiento actual (`src/`, `index.html`, `public/`)
3. Configuración real (`package.json`, `vite.config.js`, `eslint.config.js`, CSS)
4. Tests, si existen
5. Documentación técnica vigente en `docs/`
6. `README.md`
7. Documentación histórica o de changelog

Si código y docs discrepan:

1. dilo;
2. decide cuál describe el estado actual (casi siempre el código);
3. no mezcles el comportamiento viejo con el nuevo;
4. actualiza los docs afectados antes de cerrar un cambio significativo.

No borres documentación histórica. Márcala como histórica si deja de describir el comportamiento actual y sigue siendo útil. No la trates como fuente de verdad.

## No inventar

Una feature documentada no existe hasta verla en código. Antes de afirmar que algo está implementado, cruza documentación, implementación y configuración. Si no se puede determinar, dilo.

Nunca inventes endpoints, tablas, columnas, RPC, env vars, integraciones, permisos, reglas de negocio ni comandos que no estén en el repo.

## Sincronizar documentación

La documentación es parte del cambio. Después de una feature, modificación, borrado o refactor que cambie comportamiento visible, estructura, copy, tokens, tooling o seguridad:

```text
Feature / Change
      ↓
Impact Analysis
      ↓
Find Related Documentation
      ↓
Implement
      ↓
Update ALL Affected Documents
      ↓
Evaluate AGENTS.md
      ↓
Validate Consistency
```

No basta el doc “principal”. Si un cambio deja un doc incorrecto, corrígelo. Si lo deja incompleto, complétalo. Documenta el estado real, no el deseado. Si el trabajo quedó a medias, escríbelo así.

Feature nueva sin doc:

1. busca en `docs/` por la sección o el archivo;
2. confirma que no existe;
3. crea un markdown solo si el cambio necesita memoria para el siguiente agente;
4. usa el estilo de los docs actuales (español, rutas de archivo, tablas cortas);
5. no crees `feature.md`, `feature-v2.md`, `feature-final.md` sin una razón real;
6. enlaza el componente y los otros docs que toque.

No reorganices `docs/` ni renombres archivos salvo pedido explícito.

### Cuándo editar AGENTS.md

Edítalo solo si cambió una regla global, la arquitectura, una convención, la forma de `docs/`, el tooling, la seguridad, o apareció una categoría que futuros agentes deben conocer (API, base de datos, auth, pagos). No agregues una entrada por cada feature.

## Mapa de documentación

`docs/` es plano. Estos seis archivos son todos los que hay:

```text
docs/
├── ui-updates.md                  layout, glow, carruseles, orden de secciones
├── color-system-refactoring.md   tokens CSS y @theme
├── VERIFICAR-CAMBIOS.md           cómo comprobar el sistema de color
├── CONTENIDO-COMPLETO-PORTFOLIO.md  auditoría de copy, SEO y datos
├── REDISENO-COMPLETO.md           changelog del rediseño (abril 2026)
└── dependencias-seguridad.md      parches de npm audit y pnpm.overrides
```

Deriva conocida, no la “arregles” de paso:

- `ui-updates.md` es la nota de layout más cercana al `App.jsx` actual: Hero, About, Skills, Resume, Projects, Certificates, Clients, FooterCTA. El fondo de página es negro; la luz verde vive en `AmbientGlow`. No reintroduzcas partículas ni franjas `from-black` que ese doc prohíbe.
- `color-system-refactoring.md` y `VERIFICAR-CAMBIOS.md` describen tokens que siguen en `src/styles/App.css`. Varios componentes también usan utilidades crudas (`bg-black`, `bg-green-400`). No migres todo a tokens si el pedido no es ese.
- `REDISENO-COMPLETO.md` describe un `App.jsx` anterior (`bg-bg-primary`, `ProjectsTab`, sin Clients / FooterCTA / AmbientGlow). Úsalo como historia.
- `CONTENIDO-COMPLETO-PORTFOLIO.md` es una auditoría de contenido. Verifica cada dato contra `index.html`, `src/CONTANTS.js` y el componente antes de editar copy.
- `README.md` es una intro corta. No describe la arquitectura actual.
- `dependencias-seguridad.md` describe el cierre del audit (Vite 6.4.5, ESLint 9.39.5, overrides). Si vas a tocar versiones, lee ese doc y no quites overrides.

## Mapa de código

```text
index.html                 SEO, Open Graph, canonical, #root
src/main.jsx               createRoot, StrictMode
src/pages/App.jsx          orden real de secciones
src/CONTANTS.js            bio, mail y URLs (el nombre del archivo está mal escrito; no lo renombres sin pedido)
src/index.css              importa App.css
src/styles/App.css         tokens :root, @theme, animaciones
src/components/            secciones
src/components/atoms/      piezas chicas
public/                    estáticos servidos en /
```

`App.jsx` importa `Footer` y `ProjectsTab` y no los renderiza (`Footer` está comentado). `Navbar` sí entra por `Hero`. `Header`, `Description`, `Socials`, `ProjectsGrid` pueden quedar fuera del árbol renderizado. Antes de borrar un componente, busca imports y di por qué existe.

Datos de sección (clientes, proyectos, skills) viven en el componente, no en un CMS. Links globales viven en `src/CONTANTS.js`.

## Convenciones reales

Derivadas del código, no de un ideal:

- JavaScript + JSX. Hay un solo TSX: `src/components/atoms/TiltImage.tsx`. No conviertas el resto a TypeScript sin pedido. ESLint solo cubre `**/*.{js,jsx}`.
- Componentes de función. Sección en `src/components/`, pieza repetida en `atoms/`.
- Imports con extensión mezclada (`.jsx` a veces, a veces no). Imita el archivo que editas.
- Estilos: Tailwind v4 vía `@tailwindcss/vite` en `vite.config.js`. Tokens semánticos salen de `@theme` en `App.css` (`text-text-primary`, `bg-accent`, `border-border`). Animaciones de scroll y máscaras están en ese mismo CSS.
- GSAP + `ScrollTrigger` solo en `ProjectsSection.jsx`, con `@gsap/react`. El glow de ambiente no usa GSAP. Anima `transform` / `opacity`, no layout.
- `react-scroll` solo en `src/components/atoms/FloatBtnItem.jsx`.
- Copy de UI en español. Nombres de componentes en inglés.
- No hay capa de servicios, repositorios, hooks compartidos ni validación de formularios. No la inventes para “limpiar” un componente.
- Errores: no hay error boundary ni logger. No agregues infraestructura de logging sin pedido. No silencies un fallo que el usuario necesita ver.
- Enlaces externos que ya existen usan `target="_blank"` y `rel="noopener noreferrer"`. Mantén eso.

`.windsurf/rules/reglas-y-buenas-practicas.md` pide separación estricta UI/datos, wrappers de librerías y cero colores hardcodeados. El código no cumple eso de forma uniforme. No hagas un refactor masivo para obedecer ese archivo. En el archivo que tocas, sigue el patrón local. Si el pedido es de diseño, respeta `docs/ui-updates.md` por encima de esa regla genérica.

`.agents/skills/vercel-react-best-practices/` (copia también en `.windsurf/skills/`) es una guía de performance React/Next. Este repo no es Next ni tiene Server Components. Aplica solo reglas de cliente que encajen (rerenders, GSAP, listeners). Ignora reglas de RSC, Server Actions y `React.cache` mientras no exista ese stack. Skills de diseño en `.agents/skills/` se usan cuando el pedido es visual; no reescriben la arquitectura.

## Comandos

Package manager: **pnpm** (`packageManager` en `package.json`). No uses npm ni yarn.

```text
pnpm dev        vite --host
pnpm build      vite build
pnpm lint       eslint .
pnpm preview    vite preview
```

No hay `typecheck` ni `test`. No los inventes. Tras un cambio de UI, `pnpm build` es la verificación mínima. `pnpm lint` puede fallar por imports sin uso ya presentes en `src/components/FloatButton.jsx`; no lo “arregles” si no forma parte del pedido. Si el cambio es visual, revisa el flujo en el navegador cuando haya herramientas de browser.

`pnpm.overrides` en `package.json` fija versiones parcheadas de dependencias transitivas. Motivo, tabla y límites de major están en `docs/dependencias-seguridad.md`. No las quites ni las aflojes al tocar dependencias. No subas majors (Vite 8, ESLint 10) sin pedido: ESLint 9 es el peer de `eslint-plugin-react-hooks@5`.

## Seguridad

Este sitio no tiene backend. Aun así:

- no hardcodees API keys, tokens ni secrets;
- no crees `.env` con secretos commiteados; `*.local` está en `.gitignore`;
- no loguees datos personales más allá del copy público que ya está en el repo;
- links externos: `rel="noopener noreferrer"`;
- no desactives lint, CSP ni headers para “que compile”;
- al cambiar dependencias, conserva `pnpm.overrides` y vuelve a correr `pnpm audit` si el pedido es de seguridad.

Estas reglas aplican **cuando esa capa exista**. Hoy no existe. No crees tablas, policies ni endpoints para “dejar el proyecto preparado”.

### Base de datos

Antes de tablas, columnas, índices, constraints, migraciones, SQL, RPC, triggers, RLS o policies: lee el doc de esa área (créalo si la feature es nueva) y la migración real. Después: actualiza docs, revisa permisos mínimos, migraciones, tipos generados si aparecen, y tests si aparecen. RLS no reemplaza un chequeo de autorización en servidor, y un GRANT no reemplaza RLS. Privilegio mínimo. No abras una policy para salir de un `permission denied` sin saber rol, operación y si el acceso debería ser RPC.

### API

Si aparece una API, revisa método, auth, autorización en servidor (el frontend no basta), payload, validación, errores, rate limit, idempotencia y compatibilidad. Si el contrato cambia, actualiza el doc.

### Webhooks

```text
Receive → verify authenticity → validate payload → idempotency → persist → process → response
```

No asumas una sola entrega. Mantén el doc alineado con el handler.

### Pagos

Si aparecen pagos: idempotencia, firma, reintentos, eventos duplicados, estados, conciliación, logs sin PAN ni secrets. Relee el doc del flujo antes de tocarlo.

### Integraciones externas

Hoy los únicos externos son links públicos (tarjeta, redes, sitios de clientes, Netlify). No hay OAuth ni SDK de Google, Meta, WhatsApp, Resend, Stripe, Culqi o Supabase. Si se agregan scopes, keys, webhooks, payloads o endpoints, documenta cada uno y no pegues secretos en `docs/` ni en el código.

## Definition of done

Un cambio significativo no termina hasta que estén alineados, cuando apliquen:

```text
Code + Tests + Configuration + Security + Documentation
```

Tests y config de DB/API no aplican mientras no existan. La documentación sí aplica si el cambio altera comportamiento, copy, tokens, orden de secciones o tooling.

Antes de cerrar, responde sí o no:

- ¿Los docs describen el comportamiento real?
- ¿Otro doc quedó viejo, duplicado o incompleto?
- ¿Hace falta un doc nuevo?
- ¿Cambió arquitectura, seguridad, API, integración, regla de negocio, workflow o convención?
- ¿`AGENTS.md` necesita un cambio global?

Si alguna es sí, actualiza antes de terminar.

## Reporte al usuario

Después de un cambio, responde con:

```text
## Changed
## Why
## Documentation
Created / Updated / Reviewed
AGENTS.md: Updated / No changes required
## Validation
## Security
## Risks / Notes
```

Incluye archivos, comandos reales y discrepancias. No documentes features imaginarias.
