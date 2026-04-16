# Stage Crono v2 — Gravitas Solutions

Sistema de cronometraje GPS para experiencias cronometradas por stage.

## Qué incluye
- Home con sesión persistente del piloto
- 3 stages listos para usar
- Cronómetro automático por GPS
- Ranking por stage + ranking general
- PWA instalable para uso móvil

## Estructura
```
stage-crono/
├── index.html          ← Home / sesión del piloto / stages
├── crono.html          ← Cronómetro unificado (?seg=1, ?seg=2 o ?seg=3)
├── resultados.html     ← Ranking en vivo
├── assets/
│   ├── session.js      ← Sesión persistente + config Supabase
│   ├── seg01.js        ← Stage 1 · Lo Barnechea / Cajón del Arrayán
│   ├── seg02.js        ← Stage 2 · Quinchamalí
│   └── seg03.js        ← Stage 3 · Las Condes
├── icons/
├── manifest.json       ← Configuración PWA
└── sw.js               ← Service worker
```

## Flujo
- `index.html` → ingresa nombre → elige stage
- `crono.html?seg=1` → Stage 1
- `crono.html?seg=2` → Stage 2
- `crono.html?seg=3` → Stage 3
- `resultados.html` → ranking general + rankings por stage

## Notas de producto
- El sistema está planteado como experiencia cronometrada reutilizable.
- La lógica principal hoy está enfocada en móvil, GPS y sesión persistente.
- El ranking general considera la suma de S1 + S2 + S3.

## GitHub Pages
Activar en **Settings → Pages → Branch: main → /(root)**.
