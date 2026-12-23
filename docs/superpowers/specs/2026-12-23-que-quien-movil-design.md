# Qué + Quién, móvil y fluidez — diseño corto

**Intención (del director creativo):** la página solo conecta el QUÉ (la oferta) con el QUIÉN (el cliente). El CÓMO (forma, proceso, sistema, quién contrata) se discute en persona o en un siguiente filtro. Jimmy no tiene licencia/seguro propio (subcontratado por un socio): la página no menciona licencia, seguro, ni a quién "trabajamos para".

**Aprobado:** puntos 1–3 de la evaluación UX + cambios de texto qué/quién (2026-12-23).

## Cambios
1. **Textos qué/quién**
   - Cap. 02 "Cómo construimos" → "Lo que levantamos"; pasos sin numeración de proceso, descritos como oferta. Mismo 3D.
   - Cap. 03: párrafo neutro sin "trabajamos para contratistas y dueños"; se quita la fila de etiquetas "para quién".
   - Cap. 05 "Tu proyecto / Del terreno a la casa terminada" → "Proyectos / Ampliaciones y casas de bloque", sin lenguaje de proceso.
   - Meta description y JSON-LD sin "general contractors"/"GeneralContractor" (→ HomeAndConstructionBusiness).
2. **Móvil:** barra fija abajo (≤860px) con Cotizar · Llamar · WhatsApp, visible tras pasar la tarjeta; reemplaza el botón verde flotante en móvil. Barra superior con fondo sólido tras la tarjeta. Tarjeta: 1 botón principal (Cotizar) + Llamar + WhatsApp; Guardar/Compartir pasan a enlaces pequeños.
3. **Cotizador = filtro QUÉ+QUIÉN:** pregunta "¿Quién eres?" (Contratista · Dueño de propiedad · Desarrollador · Otro, una sola opción), incluida en el mensaje; ciudad con sugerencias; WhatsApp como único botón principal, correo como enlace.
4. **Fluidez:** 3D más corto (420vh → 260vh), "Saltar animación" visible como botón; three.js se carga solo al acercarse; en móvil sombras más ligeras y menor resolución. Entradas 0.8s → 0.5s. El botón de play ya no bloquea pausar el video.

## No-objetivos
Diseño visual, fotos, tarjeta 3D y colores no cambian. Nada de headers de servidor/robots/sitemap (tarea aparte). Material de Higgsfield/Tripo/Remotion: fase siguiente.

## Calls del builder
Corte de móvil 860px (coincide con el grid de contacto). Ciudades sugeridas: Miami, Hialeah, Doral, Kendall, Homestead, Miami Beach, Fort Lauderdale, Hollywood, Pembroke Pines.
