# Sistema de gestión de inventario para la venta de dulces
### Integrantes del Proyecto
* **Camila Loaiza** (CC. 1063787412) - `Maria_loaiza23232@elpoli.edu.co`
* **Ximena Barrera Mejía** (CC. 1047008096) - `Ximena_barrera23232@elpoli.edu.co`
* **Jonathan Pino** (CC. 1037599616) - `Jhonatan_pino01171@elpoli.edu.co`

# CandyLine

Software para la gestión de ventas e inventario de Candy Line, un negocio de dulces del barrio Aranjuez, en Medellín. Hoy el negocio lleva los pedidos, los clientes y los pagos en un cuaderno, sin control de inventario. Este proyecto busca reemplazar eso.

## Qué hará el sistema

- Administrar productos, categorías y unidades de medida
- Guardar proveedores, clientes, empleados y usuarios (administrador y vendedor)
- Controlar el inventario con compras y ventas
- Registrar pedidos con sus pagos, descuento, domicilio y fases
- Generar el recibo para el cliente y para el domiciliario
- Sacar reportes de ventas y de entregas por domiciliario


 <img src="https://github.com/user-attachments/assets/7ca4e04b-b7cc-4790-b1a1-0203f124b5ea" alt="Diagrama de causa y efecto" width="600">
 

## Tecnologías

PHP - PostgreSQL y Apache.

## Cómo correrlo

1. Tener instalados PHP, PostgreSQL y Apache.
2. Clonar el repositorio dentro de la carpeta pública de Apache.
3. Crear la base de datos en PostgreSQL y ejecutar el script con las tablas.
4. Poner los datos de conexión a la base de datos en el archivo de configuración.
5. Abrir el proyecto desde el navegador en `localhost`.

# Planteamiento del problema

La empresa no controla su inventario: solo vuelve a comprar un producto cuando ve que se va a acabar en la bodega o cuando ya se acabó. Además, toda la operación de ventas depende de anotaciones a mano en un cuaderno. De esa forma de trabajar salen varias dificultades:

- No se conoce la existencia real de los productos en bodega, así que las compras al proveedor son reactivas.
- No se registra la información de los proveedores ni el precio al que se compran los productos.
- Los datos del cliente se vuelven a escribir en cada pedido.
- El recibo de la venta se redacta a mano para mandarlo por mensaje al cliente y al domiciliario.
- No queda registro del avance del pedido por sus fases.
- El reporte de ventas y el conteo de los pedidos de cada domiciliario se hacen revisando el cuaderno cada fin de semana, lo que es lento y propenso a errores.
- No hay un soporte del dinero en efectivo que recibe el domiciliario durante el día y que debe llevar al negocio.

Por todo esto, el negocio necesita un software que le permita registrar los productos disponibles para controlar el inventario, guardar la información de proveedores y clientes, registrar una venta con su información y generar un recibo que se pueda enviar al cliente y al domiciliario, y sacar los reportes de ventas y de los pedidos llevados por los domiciliarios para pagarles esas entregas extras.


 <img src="https://github.com/user-attachments/assets/9821575b-9064-4083-8ea8-44aa7bc02d6e" alt="Diagrama de causa y efecto" width="600">
  

---

## Objetivos

### Objetivo general

Desarrollar un software que le permita a Candy Line llevar el control del inventario de sus productos, registrar la información de proveedores y clientes, registrar las ventas con la generación de su recibo y obtener los reportes de ventas y de los pedidos llevados por los domiciliarios.

### Objetivos específicos

1. Analizar cómo registra hoy Candy Line sus pedidos, sus compras y el pago de las entregas a los domiciliarios, mediante entrevistas con el administrador y el vendedor y la revisión del cuaderno de pedidos, para establecer los requerimientos funcionales y no funcionales del software.
2. Diseñar el modelo entidad-relación de la base de datos, las clases del sistema y las interfaces de usuario, definiendo los módulos que lo conformarán y los permisos de los perfiles de administrador y vendedor.
3. Desarrollar los módulos de administración de productos, de proveedores, clientes y usuarios, de control de inventario, de registro de ventas, de generación del recibo y de reportes.
4. Implementar el software en un servidor web, haciendo la carga inicial de los productos, proveedores, clientes y existencias, y la capacitación del administrador y del vendedor.
5. Evaluar el funcionamiento del software mediante pruebas unitarias, de integración y de aceptación con el usuario final, verificando que las funcionalidades resuelvan las causas identificadas del problema.

---

## Alcance

El proyecto consiste en desarrollar un software que le permita a Candy Line registrar los productos que tiene disponibles para llevar el control del inventario, registrar los proveedores y los clientes, registrar una venta con su información, generar un recibo para el cliente y para el domiciliario cuando aplique, y generar el reporte de ventas y el de los pedidos llevados por cada domiciliario para pagarles sus entregas extras.

### Usuarios del sistema

- **Administrador.** Registra los productos con su precio de compra y de venta, y genera los reportes de ventas y de nómina.
- **Vendedor.** Registra la venta, empaca el pedido y envía la información de la venta al cliente y al domiciliario cuando aplique.

### Lo que el sistema no va a hacer

- No genera factura electrónica ni liquida o aumenta el IVA.
- No se comunica directamente con el cliente ni con el domiciliario para enviarles el recibo. El sistema genera el recibo y el vendedor lo envía por su propio medio.

---

## Análisis de causas

A partir del problema principal hicimos un diagrama de causa y efecto (espina de pescado o Ishikawa), con seis categorías de causas: procesos, métodos de registro, información, personal, inventario, y medición y control.
