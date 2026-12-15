# Imperium Mundi: Total War

Juego de estrategia por turnos de una sola batalla, en un único archivo HTML. Eliges una nación entre 100, compras tu ejército con un presupuesto y diriges la batalla en tiempo real contra otra potencia histórica.

No necesita servidor ni instalación: todo (incluidas las banderas y las ilustraciones de campaña) va incrustado en el propio archivo.

## Cómo jugar

- **Nueva partida**: eliges nación y compras regimientos. La barra naranja marca el punto fuerte de cada país, y las estadísticas dependen de su ranking histórico.
- **Modo campaña**: siete batallas decisivas entre 1815 y 1900 (Waterloo, Ayacucho, Gettysburg, Chapultepec, Colinas de San Juan, Sedán y Sitio de Pekín). En cada una eliges bando.
- **Ranking histórico**: índice compuesto de poder hacia 1800-1830 (economía, fuerza militar, industria y proyección exterior).
- **Cómo jugar**: reglas resumidas dentro del propio juego.

Durante la batalla puedes cambiar la postura (ofensiva, defensiva o neutral) y la velocidad (x1, x2, x4).

## Ejecutarlo en local

Abre `index.html` con doble clic en cualquier navegador moderno. Solo necesita conexión a internet para cargar las fuentes de Google Fonts.

## Publicarlo en GitHub Pages

1. Crea un repositorio público, por ejemplo `imperium-mundi`.
2. Sube `index.html` a la raíz (el nombre debe ser exactamente ese).
3. En el repositorio: *Settings → Pages → Source: Deploy from a branch → Branch: `main`, carpeta `/ (root)` → Save*.
4. En un minuto estará en `https://TU-USUARIO.github.io/imperium-mundi/`.

## Estado

Probado con Chromium (Playwright) en escritorio y móvil: menú, selección de nación, formación del ejército, batalla completa hasta la victoria, modo campaña, ranking y ayuda.

Corregido en esta copia:

- **Error `S is not defined` en `draw()`**: la función usaba `S.teams` pero la variable del módulo se llama `sim`. Rompía el dibujado en cada fotograma y la batalla quedaba congelada (sin bajas).
- **Panel de resultado fuera de pantalla**: al terminar la batalla el panel quedaba por debajo del área visible y no se hacía scroll. Ahora se desplaza hasta él automáticamente.

## Créditos

Las banderas y las ilustraciones históricas están incrustadas como imágenes en el propio archivo. Las fuentes son Cinzel e Inter, servidas por Google Fonts.
