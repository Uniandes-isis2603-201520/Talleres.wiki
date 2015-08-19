# Objetivos

AL finalizar el taller el participante se habrá familiarizado:
  - Los procesos básicos que soporta maven: el concepto de ciclo de vida de la construcción de un aplicación y el manejo de dependencias
  - El protocolo HTTP 
  - El diseño de sericios Restful
  - La implementación de servicios Restful utilizando JAX RS

[API Taller 1 Rest](API Taller 1 Rest)

# Conceptos básicos

El proyecto que hace parte de este taller consiste de una clase Book que tiene como atributos su id, isbn, nombre, descripción, precio. Los requerimientos que maneja esta aplicación son crear, borrar, modificar y actualizar un libro. Igualmente se puede listar todos los libros creados. Esta aplicación no maneja ningún tipo de persistencia. Su propósito es únicamente de ilustrar la implementación e invocación a los servicios restful relacionado con <color black/yellow>el recurso books</color>. La aplicación tampoco tiene un front-end para invocar los servicios; la invocación de los servicios se va a probar a través de la herramienta [[https://www.getpostman.com/|Postman]] que permite construir las peticiones HTTP. 


