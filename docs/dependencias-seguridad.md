# Dependencias — parches de seguridad

Estado del toolchain después de cerrar el `pnpm audit` de octubre 2026. La fuente de verdad de versiones es `package.json` y `pnpm-lock.yaml`. Si este doc y el lock discrepan, manda el lock.

No hay backend. El riesgo estaba en herramientas de desarrollo y build: servidor de Vite, PostCSS, Rollup y la cadena de ESLint (minimatch, brace-expansion, js-yaml, ajv, flatted). ESLint no viaja en el bundle de producción. Vite, PostCSS y Rollup sí importan en `pnpm dev` y `pnpm build`.

Verificación vigente: `pnpm audit` en 0 (info, low, moderate, high, critical). `pnpm build` pasó con Vite 6.4.5.

Antes del parche el audit reportaba 48 avisos: 26 high, 16 moderate, 6 low. Padres directos: `vite@6.3.1`, `@vitejs/plugin-react@4.3.4`, `eslint@9.22.0` / `@eslint/js@9.22.0`.

## Versiones directas

| Paquete | Antes | Ahora | Por qué esta línea |
|---|---|---|---|
| `vite` | 6.3.1 | 6.4.5 | Los avisos de Vite 6 piden `>=6.4.4`. 6.4.5 es el último 6 parcheado. Vite 8 exige `@vitejs/plugin-react` 6. |
| `@vitejs/plugin-react` | 4.3.4 | 4.7.0 | Sigue aceptando Vite `^6`. Su `@babel/core` es `^7.28.0`, compatible con el override 7.29.7. |
| `eslint`, `@eslint/js` | 9.22.0 | 9.39.5 | ESLint 9.39 declara rangos que ya permiten minimatch 3.1.5, ajv 6.14+ y `@eslint/plugin-kit` 0.4+. |
| `eslint-plugin-react-refresh` | 0.4.19 | 0.4.26 | Parche de la misma línea 0.4. El peer sigue siendo ESLint 9 u 10. |

`eslint-plugin-react-hooks` se quedó en `5.2.0`. Su peer es ESLint `^9`, no `^10`. Por eso no se subió ESLint a 10.

pnpm avisa que `eslint@9.39.5` ya no tiene soporte de la línea 9. El audit de advisories está en 0. Subir a ESLint 10 implica subir el plugin de hooks (la 7 acepta ESLint 10) y revisar `eslint.config.js`. No hacerlo de paso.

Tailwind se quedó en `4.1.5` (`tailwindcss` y `@tailwindcss/vite`). No arrastraba una copia propia de Vite: usa el Vite del proyecto. React se quedó en `19.2.3`. Ninguno salía en ese audit.

## Overrides

`package.json` → `pnpm.overrides`. Existen porque el lock puede conservar una transitiva vieja aunque el padre acepte una versión parcheada. Cada selector cambia solo esa línea mayor.

| Selector | Versión fijada | Qué corta |
|---|---|---|
| `vite@6` | 6.4.5 | Lectura de archivos y bypass de `server.fs.deny` en el dev server |
| `postcss@8` | 8.5.31 | Lectura de `.map` vía `sourceMappingURL`; XSS en stringify |
| `rollup@>=4.0.0 <4.59.0` | 4.65.0 | Path traversal de escritura en Rollup 4 |
| `picomatch@4` | 4.0.7 | ReDoS y method injection en globs 4.0.x |
| `nanoid@3` | 3.3.20 | Bucles del generador en nanoid 3 (vía PostCSS) |
| `source-map-js@>=1.0.0 <1.2.2` | 1.2.2 | DoS del event loop al parsear source maps |
| `@babel/core@7` | 7.29.7 | Lectura de archivo vía comentario `sourceMappingURL` |
| `browserslist@4` | 4.29.4 | Crecimiento de memoria y crash con stats no confiables |
| `minimatch@3` | 3.1.5 | ReDoS de globs en la cadena de ESLint |
| `brace-expansion@1` | 1.1.21 | DoS por expansión de llaves (vía minimatch 3) |
| `ajv@6` | 6.15.0 | ReDoS con la opción `$data` |
| `js-yaml@4` | 4.3.2 | CPU cuadrática en merge keys |
| `flatted@3` | 3.4.4 | Recursión y prototype pollution en `parse()` |
| `@humanfs/node@0.16` | 0.16.8 | `copy` recursivo que sigue symlinks fuera del árbol |

`pnpm.onlyBuiltDependencies` sigue siendo solo `esbuild`. No lo quites: sin eso pnpm 10 no corre el postinstall del binario.

## Qué no hacer

- No borres ni aflojes un override para “limpiar” `package.json`.
- No subas Vite a 7 u 8, ni ESLint a 10, sin pedido y sin revisar peers (`@vitejs/plugin-react`, `eslint-plugin-react-hooks`).
- No reemplaces pnpm por npm. El lock y los overrides son de pnpm.
- Si `pnpm audit` vuelve a marcar algo, actualiza overrides o padres, el lock, este doc y la fila de `AGENTS.md` solo si cambia la regla (por ejemplo, si el proyecto pasa a Vite 8).

## Cómo volver a comprobar

```bash
pnpm audit
pnpm build
```

`pnpm lint` no forma parte de este parche. Puede seguir fallando por imports sin uso en `src/components/FloatButton.jsx`.
