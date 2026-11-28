# Misión Biosfera — juego de decisiones

Experiencia educativa interactiva del Reto 5 de Biología (201101A_2204), UNAD. El juego propone cuatro decisiones sobre *gene drive*, malaria, ecología y gestión responsable del riesgo.

**Autor:** Edwin Enrique Díaz Ditta · **Grupo:** 201101_13 · **Ingeniería Industrial**  
**Tutora:** Bibiana del Carmen Ávila García

## Contenido

- `index.html`: portada y juego como experiencia principal.
- `juego/game.js`: escenarios, ayudas y puntaje interactivo.
- `juego/index.html`: redirige a la partida principal para conservar el enlace anterior.
- `assets/site.css`: sistema visual responsive.
- `assets/selva-malaria.png`: imagen de portada local.

Las carpetas `poster/` y `escrito/` conservan los productos académicos anteriores, pero ya no aparecen en la navegación para dar protagonismo exclusivo al juego.

## Abrir y publicar

Abre `index.html` en un navegador para una vista previa. El sitio utiliza HTML, CSS, JavaScript y una imagen local; no requiere instalación ni compilación.

Para publicarlo en GitHub Pages, crea un repositorio y sube la rama `main`:

```bash
git init
git add .
git commit -m "Misión Biosfera: juego interactivo de Biología"
git branch -M main
git remote add origin https://github.com/<usuario>/reto5-biologia.git
git push -u origin main
```

Después, en GitHub abre **Settings → Pages → Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`. La dirección tendrá el formato `https://<usuario>.github.io/reto5-biologia/`.

## Nota académica

El juego es cualitativo y sus puntos son solo una guía pedagógica. La evidencia experimental de *gene drive* citada para *Anopheles gambiae* no demuestra eficacia en vectores colombianos; el juego conserva esa limitación como parte central de sus decisiones.
