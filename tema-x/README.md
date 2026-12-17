# Cantina Norte · Tema X

**Programación IV · César Arias**

Punto de venta en PHP y MySQL. El módulo amplía el mantenimiento de productos visto en clase y conserva la arquitectura Modelo–Vista–Controlador. Su base de datos es independiente de la cantina original.

## Recorrido de presentación

1. Iniciar sesión como administrador. En Usuarios, registrar una cuenta con rol Caja, buscarla y modificar su nombre.
2. Desactivar la cuenta y comprobar que se revoca su acceso. Se puede reactivar en Inactivos.
3. En Productos, crear un producto e indicar su precio en guaraníes. En Punto de venta, agregar dos unidades y confirmar el pago de ejemplo.
4. Abrir el Panel y seleccionar Hoy para comprobar el importe, las unidades, el ticket promedio y el detalle del comprobante. Cambiar el período para consultar el gráfico de ventas y los productos más vendidos.

## Instalación en XAMPP

Usar PHP 8.1 o superior con PDO MySQL. Iniciar Apache y MySQL. Colocar la carpeta que contiene index.php dentro de htdocs con el nombre ventas. Abrir http://localhost/ventas/ y completar la instalación con una base nueva. El asistente carga las tablas y permite elegir datos de ejemplo y crear la primera cuenta administradora.

Los datos privados de conexión y la contraseña de administración se generan al instalar y se excluyen del repositorio.

## Organización

- **model** contiene las consultas preparadas de usuarios, productos y ventas.
- **view** contiene los formularios, el panel estadístico y la caja.
- **controller** valida las solicitudes de cada módulo y responde con JSON.
- **config** centraliza la conexión PDO y el control de sesión.
- **database** contiene la estructura SQL y datos de ejemplo opcionales.

Proyecto de referencia de Danilo Martínez [SISTEMA_VENTAS_UNINORTE_TT](https://github.com/PDMartinez/SISTEMA_VENTAS_UNINORTE_TT).
