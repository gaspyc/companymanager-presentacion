# Presentación de la marca

Revisión: **22 de diciembre de 2026**. Proyecto local: `CompanyManager`, commit `9e8981d5`, con cambios sin commitear (las huellas se tomaron del árbol de trabajo). La revisión anterior fue la del 6 de octubre de 2026 (`d127c9d` de esta carpeta), y no tenía manifiesto.

## Para qué es esta carpeta

Es el recorrido del espacio de trabajo de la marca: un apartado por presentación, en el orden de la barra (`BRAND_MENU_ITEMS` de `workspaceMenu.js`). Facturación y Contabilidad de la marca no tienen presentación propia: Facturación se nombra desde `ajustes.html`, y la contabilidad se explica en `sede/Contabilidad.html`.

## Cómo saber si quedó vieja

```bash
python3 marca/verificar-vigencia.py --proyecto ../CompanyManager
```

Compara las huellas de `revision-proyecto.json` contra el proyecto y lista las fuentes que cambiaron con las presentaciones que las usan. Sale con 1 si hay algo para revisar. No modifica nada: al terminar una revisión, las huellas se vuelven a tomar a mano.

## Revisión del 22 de diciembre de 2026

Se cruzaron las presentaciones contra lo que cambió en el proyecto desde el 6 de octubre. Lo que se corrigió:

- **Campañas pasó a llamarse Difusión** en la barra. `campanas.html` se retituló "Difusión de la marca" y suma la solapa de email marketing (el mail lo firma la marca y lo manda cada sede). El nombre se cambió también en `home.html`, `perfiles.html`, `contestadora.html` y el mapa.
- **Ajustes de la marca se partió** (`ajustes.html`, ahora 7 diapositivas). Las solapas son Perfil de la Marca, Condiciones legales, Asistente IA y Conexiones. Las entidades fiscales se mudaron a **Facturación** de la marca (Sedes / Entidades fiscales / Datos fiscales, con los topes del mes por sede) y la página pública a su apartado propio, **Página de la Marca** (Diseño, Locales, Contacto y redes, Publicación, con vista previa). Se quedaron en la presentación con un aviso de dónde viven ahora. Diapositiva nueva: el asistente IA de adentro y las conexiones de IA externas (MCP) de afuera, con el interruptor, la dirección para pegar y el revocar.
- **Talento**: mudar a una persona ahora pide el puesto que va a tener en el destino, y la marca es un destino más (el contador, administración). El legajo de origen queda inactivo. El botón dice "Mudar".
- **Red**: diapositiva nueva "Cupones en la red". Los vales de regalo se llaman cupones en pantalla; la marca prende que valgan en todas las sedes y queda una fila "X le debe a Y" por par de sedes con "Anotar pago". El widget vive en Red, no en el Resumen Global.
- **Contestadora**: cada regla tiene su interruptor de Mercado Libre. Manda solo texto, así que una regla con enlace o teléfono no se puede prender ahí.
- **Mi Galería**: diapositiva nueva sobre la cuenta de Cloudinary propia.
- **Catálogo Maestro**: la diapositiva de herramientas suma archivar (y su aviso de stock, reservas y recetas), exportar desde un solo cuadro (Excel con fotos, PDF, copiar, .json), soltar una imagen sobre la fila, heredar especificaciones en cadena y el cajón de producto nuevo.
- **Recetas**: el costo de cada unidad es el de la tanda dividido por lo que rinde.
- **Perfiles de Sede**: el editor suma Mercado Libre y Contabilidad a los apartados; el perfil Sucursal de fábrica trae 18.
- **Mapa**: descripciones al día y `PROGRESS_KEY` nuevo (`marca_20261222_visited_`), para que lo visto antes de esta revisión no figure como visto.

Quedaron afuera, a propósito:

- **Estándares**: el cambio del período (`43a5b42c`) es menor y no cambia lo que la presentación explica.
- **Resumen Global**: fuera del nombre de Difusión, `Home.vue` no cambió nada que la presentación muestre.
- **Facturación de la marca** no tiene presentación propia. Si crece, es la primera candidata.
