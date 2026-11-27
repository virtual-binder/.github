# Contribuir a Virtual Binder

1. Abre un issue para describir el error o la mejora antes de trabajar en cambios grandes.
2. Haz un fork del repositorio correspondiente y crea una rama desde `main`.
3. Ejecuta las comprobaciones del repositorio (`npm run lint`, `npm run typecheck`, `npm run build` o las indicadas en su README).
4. Abre un pull request contra `main` con una descripción clara del cambio.

Las pull requests se revisan y fusionan únicamente por el mantenedor del proyecto. Los workflows de GitHub Actions de PRs externas requieren aprobación manual antes de ejecutarse.

No incluyas secretos, tokens, archivos `.env` ni claves `service_role` de Supabase.
