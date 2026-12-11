# get_next_line

## English
A function that reads a file descriptor line by line, whatever the buffer size. It keeps the unread data between calls with a static variable.

**Skills:** C, file descriptors, `read()`, static variables, dynamic memory, avoiding memory leaks.

## Français
Une fonction qui lit un descripteur de fichier ligne par ligne, quelle que soit la taille du buffer. Elle garde les données non lues entre deux appels grâce à une variable statique.

**Compétences :** C, descripteurs de fichiers, `read()`, variables statiques, mémoire dynamique, absence de fuites.

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```
