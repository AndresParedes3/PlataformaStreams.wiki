Para generar el ejercicio fue creado un modelo uml para definir las clases y las relaciones entre ellas, el cual esta alojado en el siguiente URL:
https://app.genmymodel.com/api/projects/_bjYugAASEe6JlLbgf0QSMg/diagrams/_bjZVkgASEe6JlLbgf0QSMg/svg

Aca se explican las relaciones:
Aplicacion tiene una asociación de composición con Plataforma, lo que significa que una aplicación puede tener una o más plataformas.
Plataforma tiene una asociación de composición con Canal, lo que significa que una plataforma puede tener uno o más canales.
Canal tiene una asociación de composición con Streamer, lo que significa que un canal está asociado a un único streamer.
Canal tiene una asociación de composición con Stream, lo que significa que un canal puede tener uno o más streams.
Streamer tiene una asociación de composición con Canal, lo que significa que un streamer puede tener un solo canal.
Stream tiene una asociación de composición con Categoria, lo que significa que un stream puede pertenecer a una o más categorías.
Categoria tiene una asociación de composición con Stream, lo que significa que una categoría puede tener uno o más streams.

Este diagrama UML representa la estructura básica de las clases y las asociaciones entre ellas la aplicación de streaming. Cada clase tiene sus propios atributos y métodos específicos que se han implementado en el código.




