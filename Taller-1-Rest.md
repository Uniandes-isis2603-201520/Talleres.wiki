# Objetivos

AL finalizar el taller el participante se habrá familiarizado:
  - Los procesos básicos que soporta maven: el concepto de ciclo de vida de la construcción de un aplicación y el manejo de dependencias
  - El protocolo HTTP 
  - El diseño de sericios Restful
  - La implementación de servicios Restful utilizando JAX RS

[API Taller 1 Rest](API Taller 1 Rest)

# Conceptos básicos

El proyecto que hace parte de este taller consiste de una clase Book que tiene como atributos su id, isbn, nombre, descripción, precio. Los requerimientos que maneja esta aplicación son crear, borrar, modificar y actualizar un libro. Igualmente se puede listar todos los libros creados. Esta aplicación no maneja ningún tipo de persistencia. Su propósito es únicamente de ilustrar la implementación e invocación a los servicios restful relacionado con <color black/yellow>el recurso books</color>. La aplicación tampoco tiene un front-end para invocar los servicios; la invocación de los servicios se va a probar a través de la herramienta [[https://www.getpostman.com/|Postman]] que permite construir las peticiones HTTP. 

# Actividades

1. Clone el Repositorio de Talleres en su netbeans. Asegurese que tiene bien organizadas sus carpetas que hacen parte de su espacio de trabajo. 

2. En el proyecto principal ejecute Clena and Build y en el proyecto BasicRest.web ejecute Run para desplegar la aplicación.

3. De acuerdo con los servicios que ofrece la aplicación y que están descritos en el [API Taller 1 Rest](API Taller 1 Rest) ejecute los distintos servicios desde postman. Primero un Get que debe devolver nada, luego varios post con objetos libros y luego de nuevo get para ver la lista de libro que creó. Ejecute también un put para modificar unos de los libros y luego get para ver los cambios reflejados.

4. Agregue la clase Author que representa los autores de los libros. 

   4.a Defina los servicios rest para:

       .  Agregar un autor a un libro dado. Suponga que la información de un autor es id, name, telephone. 

       .  Borra un autor de un libro dado.

       . Dado un libro listar sus autores.

  4.b Implemente los servicios en jax-rs

  4.c Pruebelos utilizando postman