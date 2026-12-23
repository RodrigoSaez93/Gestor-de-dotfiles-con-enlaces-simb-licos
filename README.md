# dotfiles

Herramienta mínima para gestionar dotfiles con enlaces simbólicos. El script
`dotfiles` vive en la raíz del repositorio y los ficheros se guardan en `home/`
respetando la estructura de `$HOME`.

```
repositorio/
├── dotfiles
└── home/
    ├── .bashrc
    └── .config/
        └── nvim/
            └── init.lua
```

## Uso

```sh
./dotfiles link
./dotfiles status
./dotfiles adopt ~/.vimrc
```

### `link`

Recorre `home/` y crea los enlaces simbólicos en `$HOME` que falten.

- Si el destino ya es un enlace nuestro, no hace nada.
- Si el destino existe y no es un enlace nuestro, lo mueve a `<destino>.bak`
  (o `.bak.1`, `.bak.2`, ... si ya existía un respaldo), avisa y crea el enlace.
- Crea los directorios intermedios necesarios.
- Es idempotente: repetirlo no modifica nada.

### `status`

Clasifica cada fichero de `home/` como:

- **Enlazados**: el destino es un enlace simbólico que apunta al fichero del repo.
- **Faltan**: el destino no existe.
- **Difieren**: el destino existe pero no es nuestro enlace.

### `adopt <fichero>`

Mueve un fichero existente de `$HOME` a `home/` y crea el enlace en su lugar.
La ruta debe estar dentro de `$HOME` para conservar la estructura relativa.
Si el fichero ya estaba adoptado, no hace nada. No sobrescribe ficheros que ya
existan en el repositorio.
