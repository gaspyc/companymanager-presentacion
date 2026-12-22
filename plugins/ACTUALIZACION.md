# Presentación de plugins

Revisión: **22 de diciembre de 2026**. Proyecto local: `CompanyManager`, commit `9e8981d5`, con cambios sin commitear (las huellas se tomaron del árbol de trabajo). La revisión anterior fue la del 7 de octubre de 2026, sobre `b017de0d`.

## Para qué es esta carpeta

Es un instructivo con dos lectores: quien quiere entender cómo funcionan los plugins en una sede, y quien quiere armar y publicar uno propio. Por eso todo lo técnico (campos del manifest, límites, código prohibido, mensajes de error, formato de `extract()`) está copiado del código, y lo que la app todavía no hace está marcado como **"En el plan"** o **"En prueba"**, no presentado como si anduviera.

## Qué se hizo en esta revisión

- **Se reescribieron las nueve presentaciones**, leyendo antes la tienda de plugins (`portals/plugins-store`), el router y el cargador de `system/marketplace`, la política de código y el runner aislado. Las anteriores describían un marketplace que no existe: cuatro modelos de precio, reparto de ingresos y una calculadora de ganancias, entre otras cosas.
- **Se borró `armonia.html`** ("Libertad y Armonía"): hablaba de promociones automáticas por plugin, que no existen.
- **El mapa quedó en tres columnas**: para usarlos, armar uno propio y publicarlo. Se le sacó el script que redirigía a `localhost:5173/ecosystem`.
- **La base visual se separó en `presentacion.css` y `presentacion.js`**, la misma que `tienda/`, con unas pocas clases propias al final (bloques de código, etiquetas "En el plan", la tienda).
- **La tarjeta de `mainindex.html`** dejó de prometer "monetización para developers".

## Revisión del 22 de diciembre de 2026

Se cruzaron las presentaciones contra lo que cambió desde `b017de0d`. Lo que se corrigió:

- **Las estrategias de precios de la comunidad ya están disponibles** (`d30404c4`). Ya no dependen de variables de entorno de prueba: un plugin que no es oficial corre siempre aislado, recibe hasta 200 artículos con sus precios y no toca la base. Con `"role": "pricing"` en el manifest aparece en "Seleccionar estrategia de precios", bajo "Tu biblioteca". `api.html` pasó esa tarjeta de "En prueba" a "Disponible"; `concepto.html` y `gestion.html` lo acompañan. Ya no queda ninguna etiqueta "En prueba" en la carpeta.
- **El aislamiento** (`docs/aislamiento-de-plugins.md`). Ahora es bubblewrap con seccomp: sin red, sin escribir, sin lanzar procesos, con el entorno vacío. Recibe una copia del archivo de hasta 25 MiB y corta a los 25 segundos. Sin sandbox, el servidor rechaza con 503 y no hay plan B, tampoco para lo que instala un administrador. `sandbox.html` dice además que declarar `network` o `database` no los habilita al correr.
- **El SDK público** (`5d37e0c2`). `caumart-sdk` trae los contratos y los controles. Son los únicos archivos MIT. Está en `sandbox.html`.
- **Ocultar y eliminar** (`5f9f4dc4`, `e41c627f`). El autor lo hace desde "Mis publicaciones": está en `catalogo.html` y `auditoria.html`. Las estrategias nativas dejaron de publicarse como `oficial.*`, y Explorar ya no las repite.
- **Cuotas de propuestas** (`submission_limits.py`). Cada cuenta puede tener hasta 5 propuestas pendientes, que suman a lo sumo 40 MB. A los 30 días vencen y quedan rechazadas. Está en `auditoria.html`.
- **Diseños de tienda sin código** (`c7bd0ed4`). Una sede los arma con IA en "Mis diseños", tienen su propia cola de revisión y se publican gratis. Están en `concepto.html`.
- **Precio por suscripción.** La tienda le suma "/mes" al precio, y sigue sin cobrar. Está en `monetizacion.html`.

Del manifiesto se sacaron `core/pricing/infrastructure/plugin_runner.py` y `marketplace/infrastructure/runtime_runner.py`, que se borraron. Entraron:

- `plugin_sandbox.py`, `plugin_entry.py` y `pricing/adapters/snapshot.py`;
- `plugin_zip.py`, `designs_router.py` y `submission_limits.py`;
- `pluginPrice.js` y `usePluginRoleOptions.js`.

## Lo que la presentación dice que no existe

- **Cobro de plugins.** `price`, `currency` e `is_subscription` se guardan y el precio se muestra, pero `/acquire` suma el plugin a la biblioteca sin cobrar. No hay saldo, reparto ni retiros. `monetizacion.html` lo dice así y no da porcentajes.
- **Eventos y hooks.** Un plugin de comunidad corre como importador de catálogo ("Importar con motor") o como estrategia de precios (`"role": "pricing"`). Ningún plugin reacciona a una venta o a un cambio de stock.
- **Actualizaciones por envío.** Un slug publicado no acepta un envío nuevo: la versión nueva la instala un administrador ("Forge Interno" → "Instalar y publicar") y reemplaza el código para todos.

## Hallazgos del código

- **El motivo del rechazo ya llega a la pantalla** (`b017de0d`). Antes `/submit-zip` respondía siempre "No se pudo validar el ZIP del plugin."; ahora devuelve el mensaje de la validación del ZIP (hoy en `infrastructure/plugin_zip.py`) o de la política, y `manifest.html` lo cuenta así. El genérico queda para fallas del servidor.
- **El ícono `fa-sparkles` de la etiqueta "Nuevo" en `MarketCard.vue`** es de Font Awesome Pro y sale vacío.

## Cómo se verificó

Igual que `tienda/` (ver su `ACTUALIZACION.md`): cada diapositiva entra en 780 px a 1440 × 860, también con las demos en su estado más alto (la cola con la última devolución, la ficha con la calificación guardada); sin desborde a 375 px; íconos de Font Awesome 6.5.1 libre; demos recorridas por código sin errores; todos los `href` relativos existen.

## Mantener al día

`revision-proyecto.json` registra las fuentes que se leyeron por presentación y la huella SHA-256 de cada una:

```powershell
python verificar-vigencia.py --proyecto C:\Proyectos\CompanyManager
```

Son **36 fuentes**. Las que más probablemente cambien el contenido: `infrastructure/plugin_zip.py` y `infrastructure/loader.py` (campos y mensajes del manifest), `companymanager/infrastructure/plugin_sandbox.py` (qué puede hacer un plugin al correr), `infrastructure/policy.py` (código prohibido), `api/router.py` (envío, revisión, acceso) y `domain/rules.py` (quién ve qué). Si aparece el cobro, `monetizacion.html` es la primera a reescribir, y después las etiquetas "En el plan" del resto.