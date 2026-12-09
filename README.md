# libft_page

> Biblioteca **libft** en C (proyecto de la 42 Madrid) acompañada de una guía web en desarrollo para documentar y
> probar sus funciones: *"libft Book"*.

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![42 Madrid](https://img.shields.io/badge/42-Madrid-black?style=for-the-badge&logo=42&logoColor=white)

## Descripción

Este repositorio mezcla dos cosas:

1. **La biblioteca `libft`** (`src/`): una reimplementación de funciones de la libc en C, con su `Makefile` que
   genera `libft.a`.
2. **Una guía web** (`docs/` y `guía/`): un sitio estático, aún en construcción, pensado como documentación
   interactiva de la biblioteca ("libft Book").

> La parte web está a medias: `guía/ejemplo.html` es una página de documentación ya maquetada y con estilos,
> mientras que `docs/index.html` es el esqueleto inicial y `docs/website/css/custom.css` y
> `docs/website/js/funtions.js` todavía están vacíos.

## Estructura del proyecto

```
libft_page/
├── src/                     # biblioteca libft en C
│   ├── *.c                  # funciones (ft_strlen, ft_split, ft_itoa, ...)
│   ├── libft.h              # prototipos e includes
│   ├── main.c               # pruebas manuales
│   └── Makefile             # genera libft.a
├── docs/
│   ├── index.html           # esqueleto de la web (libft Book)
│   └── website/
│       ├── css/custom.css   # (vacío)
│       ├── js/funtions.js   # (vacío)
│       └── images/          # recursos del sitio
├── guía/
│   ├── ejemplo.html         # página de documentación ya maquetada
│   └── inde.html            # borrador de aprendizaje de HTML
└── README.md
```

## Funciones de la biblioteca

Según `src/libft.h` y el `Makefile`, están implementadas, entre otras:

- **Caracteres**: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`,
  `ft_tolower`.
- **Cadenas**: `ft_strlen`, `ft_strchr`, `ft_strncmp`, `ft_strnstr`, `ft_strlcpy`, `ft_strlcat`, `ft_strdup`,
  `ft_strjoin`, `ft_strtrim`, `ft_substr`, `ft_split`, `ft_strmapi`, `ft_striteri`.
- **Memoria**: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`.
- **Conversión**: `ft_atoi`, `ft_itoa`.
- **E/S por descriptor**: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`.

## Compilación de la biblioteca

```bash
cd src
make          # genera libft.a
make clean    # borra los .o
make fclean   # borra los .o y libft.a
make re       # fclean + all
```

Para probar a mano con `main.c`:

```bash
cd src
cc -Wall -Wextra -Werror main.c *.c -o pruebas && ./pruebas
```

## Guía web

Es un sitio estático: basta abrir los archivos HTML en el navegador.

```bash
xdg-open guía/ejemplo.html   # documentación ya maquetada
xdg-open docs/index.html     # esqueleto del sitio (en construcción)
```

## Estado

- La biblioteca compila a `libft.a` con el `Makefile` de `src/`.
- La web es un trabajo en curso: hay una maqueta de documentación, pero el sitio de `docs/` no está terminado y
  no hay ningún despliegue público configurado en el repositorio.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
