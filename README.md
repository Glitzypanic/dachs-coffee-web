# Dachs Coffee · Landing demo

Concepto de landing page para una cafetería de Viña del Mar.
**Propuesta no oficial**: no está afiliada al negocio ni aprobada por él. La marca y el logo pertenecen a sus dueños.

## Qué muestra

- Un perro salchicha que se estira con el scroll y dibuja el recorrido de la página (SVG + GSAP ScrollTrigger).
- Hero con fotos rotativas y sticker de premio.
- Diseño adaptable a móvil y respeto por `prefers-reduced-motion`.

## Stack

Astro · GSAP · CSS

## Estado

En desarrollo. Las fotos, la ilustración del perro y las secciones inferiores son de muestra.

## Estructura

```text
src/
├── components/   Hero, Salchicha, Pruebas (secciones de muestra), Footer
├── data/         cliente.json: textos y enlaces
├── pages/        index.astro
└── styles/       paleta y estilos globales
```

## Desarrollo

Requiere Node 22.23.4 o superior.

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # genera dist/
```
