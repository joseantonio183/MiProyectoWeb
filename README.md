
# Mi Proyecto Web

## Descripción

Este proyecto consiste en la creación de una página web sencilla utilizando HTML.
El objetivo principal es practicar el control de versiones con Git y GitHub,
trabajando con repositorios, commits, ramas y Pull Requests.

## Índice

- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalación

Para obtener el proyecto se debe clonar el repositorio mediante el siguiente comando:

git clone https://github.com/TUUSUARIO/MiProyectoWeb.git

Una vez descargado, se debe abrir el archivo index.html
con cualquier navegador web para visualizar la página.

## Estructura

La estructura del proyecto es la siguiente:

MiProyectoWeb/
│
├── index.html
├── README.md
├── .gitignore
└── .vscode/
    └── prueba.txt

La carpeta .vscode está excluida del seguimiento de Git
mediante el archivo .gitignore.

## Mejoras

### 1. Menú de navegación

Se ha añadido un menú con dos enlaces internos:
- Sobre mí.
- Contacto.

Los enlaces permiten desplazarse directamente a los apartados correspondientes.

### 2. Tabla de información

Se ha añadido una tabla con tres columnas:
- Asignatura.
- Curso.
- Descripción.

La tabla contiene una cabecera y tres filas de datos.

## Control de versiones

Git es una herramienta que permite controlar los cambios realizados
en los archivos de un proyecto y recuperar versiones anteriores.

GitHub es una plataforma online que permite alojar repositorios Git
y colaborar con otras personas.

Las ramas permiten trabajar en nuevas funcionalidades sin modificar
directamente la rama principal. Después, los cambios se pueden revisar
y fusionar mediante Pull Requests.

En este proyecto se han utilizado dos ramas:
- feature/menu
- feature/tabla

Ambas mejoras se han incorporado a main mediante Pull Requests
utilizando Create a merge commit.
