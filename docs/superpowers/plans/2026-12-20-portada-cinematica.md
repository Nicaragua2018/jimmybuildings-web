# Portada cinematográfica + foto de Jimmy — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fondo de fotos con Ken Burns y fundidos detrás de la tarjeta de `#card`, y la foto de Jimmy en el reverso de la tarjeta.

**Architecture:** Todo vive en `html/index.html` (el sitio es un único archivo estático con `<style>` y `<script>` inline; se sigue ese patrón). Capa de fondo = `<div class="reel">` con un `<img>` por foto, animadas solo con `opacity`/`transform` en CSS; un bloque JS pequeño en el `<script>` existente rota la clase `.on`.

**Tech Stack:** HTML/CSS/JS sin dependencias. Verificación con Chrome headless (`chrome.exe --headless`), sin framework de tests (el repo no tiene).

**Spec:** `docs/superpowers/specs/2026-12-20-portada-cinematica-design.md`

## Global Constraints
- Solo se modifica `html/index.html`. No se tocan textos, logo, 3D ni otros capítulos.
- Orden de fotos: `hero, p3, p1, selfie, p2, p4, p5, p6, p7` (todas `assets/img/*.webp`, ya existen).
- Cada foto ~6 s; fundido ~1.5 s; zoom 1.0→1.12 con paneo leve, dirección alterna.
- Capa azul marino ~70–80 % de opacidad sobre las fotos; la cuadrícula actual (`#card:before`) queda encima.
- `prefers-reduced-motion: reduce` → una foto fija, sin rotación. Pausa cuando `document.hidden`.
- Solo la primera foto carga de inmediato; el resto con `loading="lazy"`/`decoding="async"` o asignando `src` tras `load`.
- No publicar (commit/push/VPS) sin visto bueno del usuario.

## Review Focus
- Legibilidad: tarjeta, botones y "Desliza…" deben leerse sobre la foto más clara (`p6`, muro blanco) → contraste comparable al actual.
- Ancho de celular (390 px): el fondo cubre toda la sección sin barra de scroll horizontal y la tarjeta no se mueve de lugar.
- Reduced motion: con la preferencia activada se ve solo `hero`, sin cambios de foto.
- Pestaña oculta: el temporizador no acumula saltos al volver (no debe avanzar varias fotos de golpe).
- Reverso de la tarjeta en celular: el círculo de Jimmy no empuja el QR fuera de la tarjeta ni desborda el texto.

Pruebas de estas cinco: Task 1 Step 4 y Task 2 Step 3.

---

### Task 1: Fondo cinematográfico en `#card`

**Files:**
- Modify: `html/index.html` — CSS del bloque `/* 01 card */` (líneas ~62–68), marcado de `<section id="card">` (~232), `<script>` principal (después del bloque `/* ---------- card: flip + tilt ---------- */`, ~422–438).

**Interfaces:**
- Produces: `<div class="reel" aria-hidden="true">` como primer hijo de `#card`, con `<img>` por foto; la foto visible lleva clase `on`. Clases CSS `.reel`, `.reel img`, `.reel img.on`, `.reel:after` (capa azul).

- [ ] **Step 1: Marcado** — insertar `.reel` con las 9 `<img alt="">` en el orden de Global Constraints; solo la primera con `src` directo y clase `on`, el resto con `data-src`.
- [ ] **Step 2: CSS** — `.reel{position:absolute;inset:0;z-index:0;overflow:hidden}`; imágenes `object-fit:cover`, `opacity:0`, transición de opacidad 1.5 s; `.on` → `opacity:1` + animación Ken Burns de 7.5 s (dos `@keyframes`, `kb-a`/`kb-b`, alternadas con `:nth-child(even)`); `.reel:after` = degradado radial/lineal `--navy`/`--deep` a ~0.72–0.85. Subir `#card:before` y `.card-zone` a `z-index:1`/`2`. En `@media (max-width:560px)` zoom máximo 1.06. En reduced-motion: sin animación, solo la primera visible.
- [ ] **Step 3: JS** — función `startReel()`: si `matchMedia('(prefers-reduced-motion: reduce)').matches` no hace nada; carga `data-src` → `src` tras `window.load`; `setInterval` de 6000 ms que mueve `.on` a la siguiente imagen ya cargada (`img.complete && img.naturalWidth`), y no avanza si `document.hidden`.
- [ ] **Step 4: Verificar** — servir local (`npx --yes http-server html -p 8080 -s` en segundo plano) y capturar:
  `chrome.exe --headless=new --hide-scrollbars --window-size=1440,900 --screenshot=desk.png --virtual-time-budget=4000 http://localhost:8080/` y lo mismo con `--window-size=390,844` → `mob.png`. Esperado: foto visible detrás de la tarjeta, tarjeta/botones legibles, sin desborde horizontal. Con `--virtual-time-budget=20000` y `--dump-dom`, la `img.on` ya no es la primera (rotó). Con `--force-prefers-reduced-motion` y 20000 ms, la `img.on` sigue siendo `hero`.
- [ ] **Step 5: Commit local** — `git add html/index.html && git commit -m "Portada: fondo de fotos con movimiento cinematográfico"` (sin push).

### Task 2: Foto de Jimmy en el reverso

**Files:**
- Modify: `html/index.html` — `.face.back` (~244–256) y CSS `.back` (~82–90).

**Interfaces:**
- Consumes: nada de Task 1.
- Produces: `<img class="jimmy" src="assets/img/selfie.webp" alt="Jimmy">` dentro de `.back`, junto al `<h2>`.

- [ ] **Step 1: Marcado** — envolver `<h2>` y `.role` con la imagen en un contenedor `.who` (flex, gap 12px).
- [ ] **Step 2: CSS** — `.back .jimmy{width:clamp(56px,12vw,88px);aspect-ratio:1;border-radius:50%;object-fit:cover;border:3px solid var(--gold)}` con `object-position` ajustado para centrar la cara (la cara está en el tercio izquierdo-superior de la selfie).
- [ ] **Step 3: Verificar** — capturar el reverso a 1440 y 390 px (añadir temporalmente `?flip` no existe: usar `--virtual-time-budget=2500`, momento en que la tarjeta se voltea sola a los 1.8 s). Esperado: cara centrada en el círculo, QR completo dentro de la tarjeta, sin texto cortado.
- [ ] **Step 4: Commit local** — `git commit -am "Tarjeta: foto de Jimmy en el reverso"` (sin push).

### Task 3: Mostrar al usuario y publicar con su visto bueno
- [ ] Enseñar `desk.png`, `mob.png` y el reverso; ajustar si pide cambios.
- [ ] Con su "sí": `git push`, y en el VPS `cd /opt/jimmybuildings-web && git pull` (vía Claude en Chrome o SSH, según lo que esté disponible); verificar https://jimmybuildings.com.
