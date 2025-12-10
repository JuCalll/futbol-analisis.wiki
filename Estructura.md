# Estructura del Proyecto

El proyecto está organizado en las siguientes carpetas principales:

- **src/**
  - Contiene todo el código fuente del programa.
  - Subcarpetas:
    - **gui/** → VentanaPrincipal.java (interfaz gráfica)
    - **logic/** → AnalizadorDatos.java (lógica del análisis)
    - **main/** → Main.java (punto de entrada)
    - **model/** → Partido.java (modelo de datos)

- **data/**
  - Contiene el archivo results.csv con los datos de los partidos.

- **bin/**
  - Contiene los archivos .class generados al compilar el proyecto.

- **.github/workflows/**
  - Contiene el archivo build.yml para automatizar tareas con GitHub Actions.

- **.gitignore**
  - Lista de archivos y carpetas que Git debe ignorar.