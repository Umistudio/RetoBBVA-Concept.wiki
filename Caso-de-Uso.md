Nombre | Inicio de sesión-caso1
------ | -------
Actor  | Usuario
------ | -------
Proposito  | Ingresar a la app
------ | -------
Resumen  | Ingresa sus datos como biometria de voz,cedula y token.
------ | -------
Precondición  | Datos o Wiffi y Smartphone
------ | -------
El usuario ingresa a la aplicación  | El asistente VUI inicia dialogo preguntando los pasos a el proceso a realizar.


Nombre | Selección Pagos (Tienda de Pagos)-caso2
------ | -------
Actor  | Usuario
------ | -------
Proposito  | Seleccionar la opción de pagos del menú, a traves del IA VUI,quien selecciona cual es el pago a realizar y el medio por el cual se realiza el pago de acuerdo a los productos.
------ | -------
Precondición  | Datos o Wiffi y Smartphone
------ | -------
El usuario debe haber iniciado sesión | Sistema.
------ | -------
El usuario selecciona mediante dialogo con el IA VUI | El IA VUI muestra el listado de los servicios a pagar y registrados,pidiendo hacer las validaciones para el pago.

Nombre | Pagar servicio  (Tienda de Pagos)-caso3
------ | -------
Actor  | Usuario
------ | -------
Proposito  | filtrar el listado de servicos de acuerdo a la seleccion del usuario.Muestra el listado de servicios registrados para pagos dentro de la aplicacion.Contara con la opción de busqueda para filtar los resultados.
------ | -------
Precondición  | Datos o Wiffi y Smartphone
------ | -------
El usuario debe haber iniciado sesión | Sistema.
------ | -------
El usuario selecciona mediante dialogo con el IA VUI el servicio,valor y medio de pago para el servico | El IA VUI filtra el listado mostrando los resultados correspondientes con la busqueda.Luego procede a las validaciones del monto,medio de pago , autenticación y confirmación del pago.

![caso1](https://github.com/Umistudio/RetoBBVA-Concept/blob/master/Documentacion/Casouso1.jpg)

![caso1](https://github.com/Umistudio/RetoBBVA-Concept/blob/master/Documentacion/CasoUso2.jpg)

![caso1](https://github.com/Umistudio/RetoBBVA-Concept/blob/master/Documentacion/CasoUso3.png)