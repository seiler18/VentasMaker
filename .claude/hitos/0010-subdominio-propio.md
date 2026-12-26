# 0010 — La tienda pasa a su propio subdominio

- **Fecha:** 2026-12-26
- **Estado:** completado
- **Commits:** el commit que acompaña a este hito

## Contexto
Jesús compró `jesusseiler.com`. La tienda compartía origen con todos sus sitios
de GitHub Pages: un fallo en cualquiera podía leer la sesión del panel (M5).

## Qué se hizo
- `ventas.jesusseiler.com`, con `base: '/'`. El DNS y el HTTPS están en
  Cloudflare.
- La dirección nueva en `importarSemilla()` de `Code.gs`. Solo corre en una
  instalación nueva: **no hay que redesplegar el backend** por esto.

## Decisiones y alternativas descartadas
- **Subdominio y no dominio propio de la tienda:** es gratis y cierra M5 igual.

## Consecuencias
- El backend, la hoja y las fotos no cambian: el front llama a la misma URL de
  Apps Script, y `Code.gs` no mira desde dónde lo llaman.
- La dirección vieja redirige.
- Lo que cada navegador guardaba (sesión, carrito, «mis pedidos») no pasa a la
  dirección nueva: hay que volver a entrar al panel. Los pedidos siguen en la hoja.
