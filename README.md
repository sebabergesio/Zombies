# Blood Strike · Planificador de builds

Planificador interactivo de la colección (64/65) del modo Zombi:

- **Conjuntos de arma**: 0 / 2 / 4 piezas de los 8 conjuntos.
- **Mejoras de 1 vez (52)**: se activan con clic.
- **Fragmentos repetibles (12)**: cantidades acumulativas con `− / +`.
- **Estadísticas en vivo**: daño, daño a cabeza/puntos débiles, daño a élites y jefes, explosivo, movilidad, cadencia, recarga, capacidad, alcance, PS, daño recibido, daño por disparo y DPS.
- **Tu build**: tira de iconos seleccionados uno al lado del otro; clic para quitar.
- **7 plantillas** por arma y guardado automático en `localStorage`.

`index.html` es autocontenido: los iconos van incrustados en base64, así que funciona sin servidor ni dependencias. La carpeta `icons/` contiene los PNG originales por si quieres reutilizarlos.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público).
2. Sube el contenido de esta carpeta a la raíz del repositorio (el archivo debe quedar como `index.html` en la raíz).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → branch `main` / folder `/ (root)` → Save**.
4. En unos segundos estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

Alternativa por terminal, desde esta carpeta:

```bash
git init
git add .
git commit -m "Blood Strike planner"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<nombre-del-repo>.git
git push -u origin main
```

Nota: los valores de los fragmentos corresponden al roll máximo y los comodines de dinero (*Abundancia*, *Inversionista*, *Reserva móvil*) se asumen al tope al seleccionarlos.
