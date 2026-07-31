# Préstamos de equipos  Aplicación para Ingeniería de Software II

Miniaplicación estática para la actividad individual de aseguramiento de calidad de software. No usa base de datos ni servidor, guarda los registros en el navegador mediante `localStorage`.

## Funcionalidad inicial

- Registra un préstamo de un equipo disponible.
- Evita registrar datos incompletos, una fecha de devolución anterior a la fecha de préstamo y el préstamo simultáneo del mismo equipo.
- Muestra los préstamos y permite registrar la devolución.
- Conserva los datos del navegador mientras no se restablezcan desde la aplicación.

## Inicio rápido

1. Copie esta carpeta a su repositorio individual o use el repositorio base como plantilla.
2. Abra `index.html` en el navegador para probarla localmente.
3. Implemente únicamente la mejora asignada en su ficha.
4. Registre dos casos de prueba en la sección final de este README.
5. Publique la aplicación en GitHub Pages y proporcione los enlaces solicitados.

## Archivos principales

- `index.html`: estructura y controles de la aplicación.
- `style.css`: diseño visual.
- `app.js`: catálogo, registros, validaciones y almacenamiento local.

## Casos de prueba de mi mejora (Ficha 09: Campo "motivo de préstamo")

| Caso | Datos de entrada / acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| CP-01: válido | Equipo: Laptop Lenovo (EQ-01). Solicitante: Ana Quispe. Motivo: "Préstamo para desarrollo de proyecto de investigación en laboratorio" (59 caracteres). Fecha de préstamo: 30/07/2026. Fecha de devolución: 02/08/2026. Acción: hacer clic en "Registrar préstamo". | El sistema debe aceptar el préstamo, guardarlo en `localStorage` y mostrarlo en la tabla con el motivo especificado y estado Activo. | El préstamo "Laptop Lenovo — Ana Quispe" con motivo "Préstamo para desarrollo de proyecto de investigación en laboratorio" apareció en la tabla y el contador mostró 1 préstamo activo. | Aprobado |
| CP-02: inválido / límite | Equipo: Laptop HP (EQ-02). Solicitante: Carlos Ruíz. Motivo: "Uso breve" (9 caracteres útiles). Fecha de préstamo: 30/07/2026. Fecha de devolución: 02/08/2026. Acción: hacer clic en "Registrar préstamo". | El sistema debe rechazar el registro, mostrar el mensaje indicando que el motivo debe tener al menos 10 caracteres útiles y no agregar ninguna fila a la tabla. | Apareció el mensaje "El motivo de préstamo debe tener al menos 10 caracteres útiles." La tabla mantuvo solo los préstamos válidos y el intento no fue guardado. | Aprobado |

## Entrega

- URL del repositorio individual.
- URL pública de GitHub Pages.
- README actualizado con los dos casos de prueba.
