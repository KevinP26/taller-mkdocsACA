# Primer programa en Python

En esta página aprenderás a ejecutar un programa sencillo que muestra un saludo personalizado.

## Ejemplo con pestañas

=== "Código Python"

    ```python
    nombre = input("¿Cómo te llamas? ")
    print(f"Hola, {nombre}. Bienvenido a Python.")
    ```

=== "Resultado esperado"

    ```text
    ¿Cómo te llamas? Kevin
    Hola, Kevin. Bienvenido a Python.
    ```

## Explicación

El programa realiza las siguientes acciones:

1. Solicita el nombre del usuario.
2. Guarda el nombre en una variable.
3. Muestra un saludo personalizado.

!!! note "Nota"
    La función `input()` permite recibir información escrita por el usuario.

## Ejecutar el programa

Guarda el código en un archivo llamado `saludo.py`.

Después ejecútalo desde PowerShell:

```powershell
py saludo.py
```
[Volver al inicio](index.md)
