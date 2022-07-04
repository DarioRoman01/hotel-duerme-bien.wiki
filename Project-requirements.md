# Sistema de pasajeros de hotel

El hotel “Duerme bien”, tiene la necesidad de generar un sistema para el registro de los pasajeros que en él se hospedan. Actualmente llevan el registro de los pasajeros y las habitaciones en plantillas Excel y se hace necesario hacer una modificación de los registros.
Las funcionalidades esperadas del nuevo sistema son las siguientes:

1.	El encargado del hotel podrá registrar habitaciones existentes en el hotel y cargarlas en sistema.

        a.	Cada habitación deberá tener un número único de identificación para poder referenciarla.
        
        b.	Se deberá agregar en el detalle de la habitación la siguiente información:

            i.	Número de habitación.

            ii.	Cantidad de pasajeros admitidos.

            iii.	Orientación.

        c.	c. No podrá eliminar habitaciones que posean pasajeros activos.

        d.	d. Al eliminar una habitación, esta no deberá perder el historial de pasajeros que la han usado.

2.	El encargado del hotel podrá registrar a los pasajeros en las habitaciones de acuerdo con el número de pasajeros que deban registrarse.

        a.	La habitación podrá ser asignada solo con el número exacto de pasajeros.

        b.	No podrán asignarse habitaciones si no cumple con el mínimo de
        
        c.	pasajeros.

3.	Para el registro de pasajeros en la habitación, el cliente deberá proveer los siguientes datos, los cuales serán registrados en el sistema:

        a.	Nombre de los huéspedes a ser alojados.

        b.	RUT de los huéspedes a ser alojados.

        c.	Tipo de habitación a ser asignada y solicitada por el cliente.

4.	El encargado podrá ver cuál de la lista de habitaciones que posee el hotel se encuentra ocupada o vacante, a través de una tabla resumen con los datos.

5.	El encargado podrá ver a través de una tabla resumen, los pasajeros que se encuentran hospedados, detallando:

        a.	Nombre del pasajero.

        b.	Habitación a la cual se encuentra asignado.

6.	El sistema deberá registrar el día y la hora en la cual la habitación fue asignada al pasajero.

7.	Para ingresar al sistema, será necesario proveer un usuario y contraseña y el sistema cargará el perfil correspondiente al usuario registrado.

8.	Existirá un administrador cuya única función es registrar nuevos usuarios al sistema (encargados de hotel).
a.	No existirán perfiles compartidos, es decir, no existirá un encargado de hotel que a la vez sea administrador.

9.	Los clientes no tendrán acceso al sistema, solo interactuarán a través del encargado de hotel.

10.	Se deberá asociar un costo por pasajero hospedado. El valor del costo del pasajero es de $20.000, esto deberá ser agregado a la asignación de la habitación, como costo de ésta.

11.	Un pasajero podrá reservar más de una habitación, en caso de que la cantidad de pasajeros supere el número máximo de la habitación más grande.
a.	Ej. Son 5 pasajeros, pero la habitación más grande es de 3 personas; se le podrán asignar 1 habitación de 3 y una de 2.

12.	Se definirá un pasajero responsable de las habitaciones contratadas, y este deberá quedar registrado en la asignación, pudiendo estar en una habitación en donde no se encuentre alojado.
a.	Se deberá identificar si es el pasajero responsable, y si se encuentra alojado en la habitación. En caso de que sea el responsable, pero no se encuentre alojado, este no deberá contar en la cantidad de pasajeros por habitación.

