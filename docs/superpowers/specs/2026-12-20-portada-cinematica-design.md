# Portada cinematográfica + foto de Jimmy (capítulo 1 · tarjeta)

## Intención
La portada (`#card`) hoy es una cuadrícula azul estática. El usuario quiere personas, movimiento y una sensación
"profesional y cinematográfica", y que Jimmy le ponga cara al negocio para generar confianza.

## Enfoques considerados
- **A. Solo foto de Jimmy en la tarjeta**: simple, pero no da movimiento.
- **B. Solo fondo cinematográfico**: movimiento, pero el negocio sigue sin cara.
- **C. Ambos** ← elegido por el usuario.

## Diseño
1. **Fondo en movimiento** detrás de la tarjeta, dentro de `#card`:
   - Secuencia de fotos existentes en orden: `hero`, `p3`, `p1`, `selfie`, `p2`, `p4`, `p5`, `p6`, `p7` (primero las que tienen personas).
   - Cada foto ~6 s con efecto Ken Burns (zoom lento 1.0→1.12 y paneo leve, dirección alterna) y fundido cruzado de ~1.5 s.
   - Capa azul marino encima (degradado `--navy`, ~70–80 % de opacidad, más oscuro al centro y abajo) + viñeta, para que la tarjeta y los botones sigan legibles. Se conserva la cuadrícula actual muy tenue encima.
   - Solo CSS (transform/opacity, animado por GPU) + un JS mínimo que rota la clase activa; las fotos se cargan después de la primera, para no frenar la carga inicial.
   - Móvil: mismo efecto con zoom más corto. `prefers-reduced-motion`: una sola foto fija, sin animación. Se pausa cuando la pestaña no está visible.
2. **Foto de Jimmy en el reverso de la tarjeta**: círculo (~72–96 px) con borde dorado junto al nombre, arriba de los datos de contacto. Recorte centrado en la cara de `selfie.webp`.

## Fuera de alcance
- Cambiar textos, otros capítulos, la animación 3D o el logo.
- Fotos nuevas: si el usuario manda más fotos con personas, se agregan a la secuencia después (solo hay que sumar archivos a la lista).

## Decisiones mías (corregibles)
- Duración, zoom y opacidad de la capa arriba indicados.
- La foto de Jimmy va en el reverso (el frente conserva el logo).
- Se asume que `selfie.webp` es Jimmy.

## Publicación
Probar en local (escritorio + ancho de celular), mostrar al usuario, y solo con su visto bueno: commit, push y `git pull` en el VPS.
