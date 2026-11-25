# Diagramas

Los archivos originales están en la carpeta [docs/diagramas](https://github.com/BryanL22/ProyectoSoftware/tree/main/docs/diagramas) del repositorio.

## 1. Diagrama de clases del modelo de negocio

![Diagrama de clases del modelo de negocio](https://raw.githubusercontent.com/BryanL22/ProyectoSoftware/main/docs/diagramas/diagrama-clases.png)

La clase central es **Producto**, una entidad JPA que se guarda en la tabla `productos`. El precio se maneja como `BigDecimal` para evitar errores de redondeo, y las fechas de creación y actualización se asignan solas con `@PrePersist` y `@PreUpdate`. La API no expone la entidad: los datos entran en **ProductoRequest** y salen en **ProductoResponse**, ambos escritos como `record`. **ProductoMapper** convierte entre estos objetos y la entidad, y **ProductoRepository** hereda de `JpaRepository` las operaciones de guardar, buscar, listar y eliminar.

## 2. Diagrama de clases del patrón Strategy

![Diagrama de clases del patrón Strategy](https://raw.githubusercontent.com/BryanL22/ProyectoSoftware/main/docs/diagramas/diagrama-patron-strategy.png)

El patrón GoF aplicado es **Strategy**, para ordenar el listado de productos por id, nombre, precio o stock. La interfaz **EstrategiaOrdenamiento** define el criterio y cada clase concreta (**OrdenPorId**, **OrdenPorNombre**, **OrdenPorPrecio**, **OrdenPorStock**) implementa uno. **SelectorOrdenamiento** recibe todas las estrategias que registra Spring y entrega la que corresponde al parámetro `orden` de la petición. **ProductoServiceImpl** actúa como contexto: usa la estrategia a través de la interfaz sin saber cuál recibió. Para agregar un criterio nuevo basta con crear otra clase anotada con `@Component`.

Ejemplo: `GET /api/v1/productos?orden=precio&direccion=desc`

## 3. Diagrama de arquitectura

![Diagrama de arquitectura](https://raw.githubusercontent.com/BryanL22/ProyectoSoftware/main/docs/diagramas/diagrama-arquitectura.png)

La aplicación sigue el modelo de tres capas dentro de un contenedor de Spring Boot: presentación (**ProductoController**), negocio (**ProductoServiceImpl** y las estrategias de orden) y persistencia (**ProductoRepository** con Hibernate). PostgreSQL corre en un segundo contenedor, y Docker Compose crea la red interna `crud-net` que los conecta. Los clientes de la API son la página web, Swagger UI y Postman. Fuera de los contenedores quedan GitHub, para el control de versiones, y SonarQube, para el análisis de calidad.

[Volver al inicio](Home)
