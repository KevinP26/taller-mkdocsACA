````markdown
# Instalación de Python

Antes de comenzar a programar, debes comprobar que Python esté instalado correctamente.

## Comprobar la versión

Abre PowerShell y ejecuta:

```powershell
py --version
````

Deberías obtener un resultado parecido a:

```text
Python 3.x.x
```

## Comprobar pip

Ejecuta:

```powershell
py -m pip --version
```

`pip` es la herramienta utilizada para instalar paquetes de Python.

!!! warning "Importante"
Descarga Python únicamente desde fuentes oficiales y revisa cuidadosamente el nombre de los paquetes antes de instalarlos.

## Crear un entorno virtual

Para crear un entorno virtual:

```powershell
py -m venv .venv
```

Para activarlo en PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Cuando esté activado, aparecerá `(.venv)` al inicio de la terminal.

Continúa con el [primer programa en Python](primer-programa.md).

[Volver al inicio](index.md)

```
```
