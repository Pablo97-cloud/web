# Guía de contribución

Gracias por interesarte por este proyecto.

## Antes de empezar

- Lee el README para conocer la estructura del sitio.
- Actualiza tu copia con `git pull` antes de crear una rama.

## Ramas

Trabaja siempre en una rama con un nombre corto y descriptivo:

```sh
git switch -c nombre-de-la-rama
```

No escribas directamente en `main`.

## Commits

Escribe mensajes en imperativo, en minúscula y con un prefijo que indique
el tipo de cambio:

- `feat:` nueva funcionalidad
- `fix:` corrección de un error
- `docs:` cambios en la documentación
- `style:` cambios de formato que no afectan al comportamiento

Ejemplo: `docs: explica cómo clonar el repositorio`.

## Estilo del código

- HTML con sangría de dos espacios.
- CSS con una propiedad por línea.
- Textos en español y con tildes correctas.

## Pull requests

Envía tu rama con `git push -u origin rama`,
abre una pull request en GitHub y pide una
revisión. Se fusiona cuando está aprobada.
