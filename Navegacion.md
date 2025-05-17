En su primera versión la aplicación esta limitada, solo se puede comprar un producto al mismo tiempo, puesto que nos haría falta una tabla mas en la BD, detalle_pedidos, y no se ha implementado por falta de tiempo la funcionalidad.

Tiene tres formatos de presentación en función del tipo de usuario que acceda a la aplicación. Si es un usuario anónimo, que no se ha registrado, solo tiene acceso a ver la lista de productos y el detalle de los mismos sin datos de proveedores ni de unidades en stock.

![image](https://github.com/user-attachments/assets/990de616-64ad-4dc3-ac50-32ed183f3e06)

![image](https://github.com/user-attachments/assets/e3c2c18b-bef4-49f6-8d87-00517b121423)

Sin embargo, si es un usuario registrado, dicho usuario podrá acceder a la lista de producto, a su detalle y tendrá la opción de realizar una compra. También tiene acceso a sus datos como usuario y a la posibilidad de cambiarlos. En una versión futura, se le implementara su lista de pedidos realizados.

Por ultimo el Administrador, puede hacer de todo. Puede dar de alta, baja, modificar y eliminar usuarios, proveedores y productos, sin ningún tipo de restricción. Además se han incorporado restricciones en la creación de usuarios administradores, solo un admin puede crear a otro admin. Su vista de detalle del producto también esta ampliada, puesto que puede ver el numero de unidades en stock y datos del proveedor que le suministra el producto.

![image](https://github.com/user-attachments/assets/2576032e-3af0-4fbc-91f0-399e77b0b44d)


