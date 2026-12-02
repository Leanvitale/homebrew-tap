# Pruneo para Homebrew

[Pruneo](https://pruneo.app) limpia tu Mac sin borrar lo que importa: separa lo seguro, lo que conviene revisar y lo que no se toca nunca, y lo que limpia queda 48 horas en cuarentena.

```bash
brew install --cask pruneo
```

Desde el 02/12/2026 Pruneo está en Homebrew oficial (`homebrew-cask`): no hace falta este tap. Si ya lo agregaste,
sigue funcionando y recibe las versiones nuevas; para pasarte a la receta oficial:
`brew untap leanvitale/tap` y volver a instalar con el comando de arriba.

También instala el comando `pruneo` para la terminal (`pruneo scan`, `pruneo clean`, `pruneo quarantine`).

- Actualizar: `brew upgrade --cask pruneo`
- Desinstalar: `brew uninstall --cask pruneo` (con `--zap` borra también ajustes, cuarentena y limpiezas programadas)

Este repositorio solo tiene la receta de instalación. Pruneo se descarga firmada y notarizada por Apple desde [pruneo.app](https://pruneo.app).
