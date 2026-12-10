# Seguimiento Hyenas · BBI Company

App de seguimiento de clientes estilo Tinder para el equipo Hyenas.

- **Derecha = Sigue**: qué pasó, próxima acción y fecha.
- **Izquierda = No sigue**: motivo, marcar Caído o pasarlo a un compañero u otro equipo.
- **Arriba = Propuesta / idea en conjunto**: se publica en "Ideas del equipo".
- **Abajo = Después**: manda la ficha al final del mazo.
- Las fichas con datos faltantes (@, plan, monto, estado) quedan bloqueadas hasta completarlas.
- Tocá cualquier recuadro de la ficha para editarlo. Cada cliente guarda fecha, hora y autor de la última modificación.
- Botón **Nuevo cliente** para dar de alta, con aviso si el @ ya existe.
- **Lista** con buscador y "Copiar para Excel" (columnas A a K de la pestaña Hyenas).

Equipos: Kesi · Irina · Angie / Santi · Skill / Esteban · Joaquín.

## Cómo se usa

Es un solo archivo, `index.html`, sin instalación. Se abre directo en el navegador o se publica con GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root).

## Dónde se guardan los datos

- **Fuera de Claude (este repo, GitHub Pages o abrir el archivo):** la app arranca con los datos de la planilla
  que vienen dentro de `index.html` y guarda los cambios en el navegador de cada persona (localStorage).
  **No se comparten entre vendedores ni entre dispositivos.** Para pasar los cambios a la planilla, usá "Copiar para Excel".
- **Versión compartida del equipo:** el link de Claude, donde todos ven y guardan en la misma base.

## Importante: datos de clientes

`index.html` trae adentro los clientes de la planilla (usuarios de Instagram, montos, observaciones).
**Subilo a un repositorio privado.** Si lo hacés público, cualquiera puede ver esa información.
