# Presentación de la sede

Revisión: **15 de septiembre de 2026**. Proyecto local: `CompanyManager`, commit `076db513af19eae529749687014e2febd4e0ce07`.

El árbol tenía trabajo sin commitear el día de la revisión —un refactor de estilos compartidos que toca cuarenta archivos— y las huellas del manifiesto salen del **árbol de trabajo**, no del commit. Se revisó que ese refactor fuera cosmético (mueve reglas CSS repetidas a una hoja común) y no cambiara ninguna de las afirmaciones de las presentaciones.

## Qué se hizo en esta revisión

- **Se alinearon las 25 presentaciones con el código**, una por una, leyendo la vista Vue y el módulo de backend que le corresponde antes de escribir.
- **Se eliminó el resumen de cierre** que estaba pegado al final de 17 presentaciones. No describía lo que cada módulo hace hoy y estaba escrito en otro lenguaje visual (`actualizacion.css`, `sync-content`, `sync-grid`, `demo-window`), así que desentonaba con el resto de su propia presentación. Ninguna presentación conserva ya una diapositiva `sync-slide`.
- **Ocho presentaciones se escribieron de cero** sobre el motor de diapositivas del resto —no sobre la maqueta genérica—: Campañas, Servicios, Presupuestos, Impuestos, Actividad, Contestadora, Alquileres y Fabricación.
- **Las otras diecisiete se corrigieron por dentro**: se rehicieron las maquetas que habían quedado viejas (el ticket del POS, el panel de envíos, el editor de pedidos, los KPI del inicio), se sacó la copia que el código no respalda y se sumaron diapositivas donde faltaba materia.
- **El mapa quedó en 25 apartados**, con descripciones fieles y sin ninguno marcado «En preparación».

## Cómo se verificó cada presentación

Para todas, en este orden:

1. **Altura**: a 1440 × 860 el contenido de cada diapositiva entra en el presupuesto de 780 px, medido sobre el `scrollHeight` real de `.slide-content-wide`, no a ojo.
2. **Ancho**: sin desborde ni recorte horizontal, ni a 1440 px ni a 375 px.
3. **Orden en el teléfono**: el título va primero y las notas al final. Lo que cuelga de la diapositiva sin `order` propio se subía arriba del título; se corrigió en las 25.
4. **Íconos**: se comprueba que cada clase de Font Awesome resuelva a un glifo en la versión 6.5.1 libre, porque un ícono inexistente no falla, se dibuja vacío.
5. **Enlaces**: los nombres de archivo coinciden en mayúsculas y minúsculas, que en un servidor sensible a mayúsculas es la diferencia entre navegar y un 404.
6. **Aritmética**: donde una diapositiva afirma que los números cierran, se recalcularon con `Decimal` siguiendo la fórmula del backend. Eso cambió cifras en Presupuestos, Impuestos, Alquileres y Fabricación.

## Agregado el 7 de octubre de 2026: Proyectos y Obras

`Obras.html` se escribió leyendo `frontend/src/modules/features/projects` entero y el módulo `companymanager/modules/projects` (commit `c0ea4380`). Sumó un apartado al mapa, que pasa a 26, y 31 fuentes al registro, con su huella de ese día. Las huellas de las otras 25 presentaciones siguen siendo las del 15 de septiembre.

Se verificó igual que las demás: altura a 1440 × 860 con las demos en su estado más alto, ancho a 1440 y a 375 px, íconos, y las seis demos recorridas sin errores. Los números de los ejemplos siguen las fórmulas del backend: el resultado y el saldo del tope (`store_sqlmodel.py`), el costo al terminar y el desvío de una partida (`budgets.py`), el avance ponderado (`tasks.py`), el límite del 100% y el cierre con centavos (`certificates.py`), y los totales de facturas y cobros.

## Agregado el 21 de noviembre de 2026: Contabilidad y Mercado Libre

Dos apartados nuevos y dos corregidos, a partir de lo que el ecosistema público de CompanyManager (`tensorData.json`) empezó a anunciar:

- **`Contabilidad.html`** (nuevo): partida doble, asientos automáticos proyectados, estados contables con anexos y notas, ajuste por inflación, cierre del ejercicio y el puesto «Contador». El ejemplo de la venta de $121.000 sigue las cuentas de `domain/automatic.py`.
- **`MercadoLibre.html`** (nuevo): publicación y barrido, la comisión exacta (el ejemplo sigue `precio_que_compensa` de `domain/fees.py`), combos, descuentos, catálogo, la venta como pedido con sus tres filas en el libro, las preguntas y lo que todavía no hace.
- **`Impuestos.html`**: la diapositiva de alcance decía que retenciones y archivo digital estaban «Todavía no»; las dos están hechas. Se sumaron las solapas Declaración, Retenciones e Ingresos Brutos a la maqueta y una diapositiva con lo que se presenta.
- **`Fabricacion.html`**: una diapositiva para «fabricar al vender».

El mapa pasa a 28 apartados. En `revision-proyecto.json` se registraron solo las fuentes **nuevas**, con su huella de este día: las que ya estaban conservan la del 15 de septiembre, porque el resto de Impuestos y Fabricación no se volvió a revisar contra ellas, y `verificar-vigencia.py` las sigue señalando.

Las cuatro se midieron con Firefox headless por WebDriver: a 1440 × 860 la diapositiva más alta mide 681 px (Fabricación, que ya estaba así) y la más alta de lo nuevo 572 px, todas dentro de 780. El `scrollWidth` de 1584 px que aparece a 1440 lo dan las luces de fondo con `right: -10vw`; el `overflow: hidden` del body las recorta y no hay scroll. En el modo celular Firefox no achica la ventana por debajo de unos 488 px, así que el ancho de 375 px queda por mirar en un teléfono o con el modo responsive del navegador.

## Contenido revisado el 22 de diciembre de 2026

Después de rehacer Mercado Libre y Contabilidad se revisó el contenido de cada presentación contra lo que el código cambió desde septiembre. Las diapositivas nuevas van antes de la de navegación, con el mismo armado (`grid-split`, maqueta en `glass-panel` con `min-width: 0`), y cada una se miró a 1440 y a 375 px.

- **Tienda**: el checkout pasa a «Los Caminos de Pago» (la transferencia es un paso aparte, con centavos, «Copiar alias» / «Copiar importe» y comprobante; cuenta corriente). Trece diseños en vez de siete. Nueva «Lo que Vende Solo»: cupones, puntos, cupones de regalo, opiniones con foto, comprados juntos, avisame cuando vuelva, suscribite y ahorrá, botón de WhatsApp.
- **Promociones**: la solapa «Comprados juntos» (diapositiva nueva), el modo Surtido de los combos y la papelera.
- **Catálogo**: exportar a Excel con fotos, y una diapositiva de archivados, la foto que se suelta sobre la fila, el costo a mano que deja rastro y las características para Mercado Libre.
- **Operaciones**: los contextos, el cobro con cheque y una diapositiva de envíos con Andreani (cajas, cotización en el checkout, carga sola al cobrar).
- **Proveedores**: el remito en PDF que se suelta en la pantalla, serie y ubicación al recibir, y una diapositiva de costos de importación (`docs/costos-de-importacion.md`).
- **Facturación**: nueva «Los Topes de la Marca» (cupo por CUIT, porcentaje por sede, máximo por ticket; frenan solo la automática y la campana avisa) y remito/factura que se imprimen en la computadora y se descargan en el celular.
- **Mercado Libre** (después de rehecha): combos a elección con «Determinar productos» y «Completar la ficha sola», del 19 de diciembre.
- **Contestadora**: nueva diapositiva de preguntas de Mercado Libre (regla por regla, sin datos de contacto).
- **Inicio de la sede**: el KPI «Balance en Caja» se llama «Neto», y el tercer tablero es el de la sede **con insumos** (`handles_supplies`), no un tipo «fábrica».
- **Campañas pasó a Difusión** en Contestadora, Inversiones, Promociones y el índice; la publicidad vive en Gastos e Inversiones.
- Antes, en esta misma revisión: Difusión, POS, Clientes, Caja (cheques), Rentabilidad, Ajustes, Inversiones (rentabilidad de la inversión), Encargados (asistencia), Presupuestos (enlace y seguimiento) e Inventario (ubicaciones y toma).

Fabricación, Obras, Alquileres, Actividad, Agenda, Servicios, Rondas e Impuestos se leyeron contra sus commits y no necesitaron cambios de contenido: se volvieron a firmar en el manifiesto.

## Rehecho el 22 de diciembre de 2026: Mercado Libre y Contabilidad con la estética del resto

Las dos presentaciones del 21 de noviembre estaban armadas como documento —texto centrado, tablas y tarjetas de letra chica, sin maquetas— y desentonaban con las otras 26. Se reescribieron sobre el motor y la hoja de estilos de `Caja.html`: título a la izquierda (`grid-split` / `text-block`), párrafos de 20 px y, del otro lado, una maqueta de la pantalla en `glass-panel`.

- **`MercadoLibre.html`** (9 diapositivas). Mercado Libre ya no es una solapa de Ajustes: es un apartado con cuatro solapas (`views/MercadoLibre.vue`), y la presentación las recorre. **Resumen**: los KPI (ventas, facturado, «comisión, envío e impuestos», «te queda») y el panel «Para hacer» de `MarketplaceOverview.vue`. **Publicaciones**: las pestañas Por publicar / Publicados / Excluidos, el colchón, «En revisión», «Solo stock» y los rangos de precio a evitar. **Traer de Mercado Libre**: la cuenta que ya vendía, vincular con un producto o un combo, «Sincronizar esta», las pausadas sin stock. **Ajustes del canal**: el ejemplo de la comisión exacta, que sigue `precio_que_compensa` (11.000 ÷ 0,86 = 12.790,70). Después, combos, descuentos (5 % a menos de 80 %, hasta 14 días, 7 días de precio estable: `domain/discounts.py`) y catálogo; la venta en el libro **con la retención** (SIRTAC, a Percepciones y retenciones sufridas, `ledger_entries.py`), que en noviembre no existía; y las preguntas, con las mismas prohibiciones de `marketplace_answer_problems`. Lo que todavía no hace se volvió a mirar: facturar sola, asentar la liberación de la plata y otros marketplaces siguen sin estar.
- **`Contabilidad.html`** (7 diapositivas). El contenido seguía vigente; se pasó a maquetas de `AccountingBooks.vue` (las siete solapas, el Diario con el ejemplo de $121.000, la Situación patrimonial con el resultado sin cerrar, Ejercicios con el IPC y el cierre) y se sumó la retención de Mercado Libre entre los orígenes de un asiento. Los permisos del puesto «Contador» salen de `rolePermissions.js` (`accounting` lectura y escritura, `finances` y `billing` solo lectura).

Las cuentas de las maquetas se recalcularon: el asiento de Mercado Libre (12.790,70 − 2.790,70 − 1.350,00 − 127,91 = 8.522,09 en Deudores) y la Situación patrimonial (Activo 5.420.000 = Pasivo 1.870.000 + PN 3.550.000, y lo mismo en el comparativo).

Se midieron con Chromium headless: a 1440 × 860 ninguna diapositiva pasa de 780 px, y a 375 px de ancho no hay desborde lateral. En `revision-proyecto.json` las dos presentaciones apuntan a las fuentes que se leyeron este día, con su huella nueva. Se sacaron `intake.py` y la ruta vieja de `MarketplaceListingsPanel.vue` en `features/settings`. Los docs de Mercado Libre conservan la huella de noviembre porque no se releyeron enteros. El resto de la sede **no** se revisó en esta pasada.

## Alcance

Esta carpeta es una presentación HTML, no una copia ejecutable de la aplicación Vue. Los ejemplos visuales contienen datos ficticios y no reproducen píxel por píxel la interfaz actual. No conectan con APIs, no cobran ni emiten comprobantes. Las prestaciones descritas se revisaron contra el código local; la disponibilidad en una instalación depende de permisos, configuración e integraciones.

Fabricación es un módulo que la sede puede sumar: desde que el menú es un catálogo único, el tipo de nodo elige con qué arranca la barra y no qué módulos existen. Actividad y Presupuestos son pantallas a las que se llega desde otros accesos; el mapa presenta capacidades, no copia el orden de la barra lateral. Facturación corresponde al historial de ventas (`sales-history`). Contestadora vive dentro del espacio de Campañas, en su sección de mensajes. Pantallas móviles, cola y reposición se describen dentro de sus módulos.

## Mantener al día

`revision-proyecto.json` registra, por presentación, las fuentes que se leyeron para escribirla y la huella SHA-256 de cada una. Para detectar cambios sin modificar archivos:

```powershell
python verificar-vigencia.py --proyecto C:\Proyectos\CompanyManager
```

Son **124 fuentes** y el script nombra qué presentación revisar por cada una que cambió. Un cambio de fuente indica que hay que mirar ese contenido, no que toda la presentación esté desactualizada. Las rutas nuevas del proyecto también deben compararse con el mapa: una pantalla que no está en `index.html` no la va a señalar ningún hash.

Los scripts antiguos `patch_missing.js`, `precision_fix.js`, `precision_fix_safe.js` y `add_f_shortcut.js` son parches históricos: no forman parte de la ejecución de las páginas y no deben reaplicarse sobre esta revisión.

## Correspondencia con el código

Rutas relativas a la raíz de CompanyManager. Se nombra la fuente principal; el manifiesto lista las demás fuentes de cada presentación.

| Presentación | Fuente principal |
| --- | --- |
| [Inicio de la sede](BranchDashboard.html) | `frontend/src/modules/workspaces/branch/views/Home.vue` |
| [Punto de Venta](POS.html) | `frontend/src/modules/workspaces/branch/views/POS.vue` |
| [Ajustar Catálogo](Catalogo.html) | `frontend/src/modules/features/catalog/views/Staging.vue` |
| [Tienda en Línea](Tienda.html) | `frontend/src/modules/workspaces/branch/views/Storefront.vue` |
| [Clientes](Clientes.html) | `frontend/src/modules/workspaces/branch/views/Customers.vue` |
| [Turnos](Agenda.html) | `frontend/src/modules/workspaces/branch/views/Bookings.vue` |
| [Servicios](Servicios.html) | `frontend/src/modules/workspaces/branch/views/Services.vue` |
| [Promos y Combos](Promociones.html) | `frontend/src/modules/workspaces/branch/views/Promotions.vue` |
| [Inventario](Inventario.html) | `frontend/src/modules/workspaces/branch/views/InventoryRouter.vue` |
| [Fabricación](Fabricacion.html) | `frontend/src/modules/workspaces/factory/views/Production.vue` |
| [Alquileres](Alquileres.html) | `frontend/src/modules/workspaces/branch/views/Rentals.vue` |
| [Pedidos](Operaciones.html) | `frontend/src/modules/workspaces/branch/views/Operations.vue` |
| [Despachos](rondas.html) | `frontend/src/modules/workspaces/branch/views/Logistics.vue` |
| [Proveedores](Proveedores.html) | `frontend/src/modules/workspaces/branch/views/Suppliers.vue` |
| [Presupuestos](Presupuestos.html) | `frontend/src/modules/workspaces/branch/views/SalesQuotes.vue` |
| [Facturación](Facturacion.html) | `frontend/src/modules/workspaces/branch/views/SalesHistory.vue` |
| [Finanzas](Caja.html) | `frontend/src/modules/workspaces/branch/views/FinanceDashboard.vue` |
| [Auditoría de rentabilidad](Auditoria.html) | `frontend/src/modules/workspaces/branch/views/Auditor.vue` |
| [Gastos e Inversiones](Inversiones.html) | `frontend/src/modules/workspaces/branch/views/Investments.vue` |
| [Impuestos](Impuestos.html) | `frontend/src/modules/workspaces/branch/views/TaxBooks.vue` |
| [Contabilidad](Contabilidad.html) | `frontend/src/modules/workspaces/branch/views/AccountingBooks.vue` |
| [Mercado Libre](MercadoLibre.html) | `frontend/src/modules/workspaces/branch/views/MercadoLibre.vue` |
| [Actividad](Actividad.html) | `frontend/src/modules/workspaces/branch/views/Activity.vue` |
| [Campañas](Campanas.html) | `frontend/src/modules/workspaces/brand/views/Campaigns.vue` |
| [Contestadora](Contestadora.html) | `frontend/src/modules/workspaces/brand/components/campaigns/AutoResponderPanel.vue` |
| [Equipo y Roles](Encargados.html) | `frontend/src/modules/workspaces/branch/views/Staff.vue` |
| [Ajustes](Ajustes.html) | `frontend/src/modules/workspaces/branch/views/Settings.vue` |
