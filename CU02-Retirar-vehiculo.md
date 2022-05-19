## Calcular y mostrar
## Identificación

| Campo | Información |
| -----| ---- |
| Autor | MarcoanPolo - 17/03/2022 |
| Nombre | Retirar vehículo |
| Descripción | Solicitara la placa del vehículo que el usuario quiera retirar, validara que esta se encuentre dentro, mostrara el tiempo que lleva según el tiempo de ingreso y de salida, y hará la conversión para mostrar el monto que debe de pagar por el uso del parqueadero. |
| Datos entrada| Hora de salida y placa. |
| Datos salida| Tiempo dentro del parqueadero, precio proporcional al tiempo. |
| Actor | Usuario |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/101824332/169351932-cf22f0d7-efb5-4c7b-b24b-e01286dca4f4.png)|

## Flujo

| Actor | Sistema |
| -----| ---- |
| 1. Registrar hora de salida y placa.|  |
| 2. Hacer click sobre botón "Guardar". | 3. Validar que los datos no estén vacíos.  |
| | 4. Calcular el tiempo que estuvo el vehículo. |
| | 4. Hacer la conversión de tiempo a dinero según el precio por hora. |
| | 5. Generar el mensaje con el tiempo de estadía del carro y el precio a pagar. |
| | 6. Informar de que hay un cupo libre más. |
## Excepciones

| Paso | Solución |
| -----| ---- |
| 3. Los datos son vacíos. | 3.1. No almaceno. |
|  | 3.2. Mensaje en pantalla "Datos vacíos". |
|  | 3.3. Volver a la pantalla de retirar cupo. |
| 4. La placa no se encuentra. | 4.1. La placa esta mal escrita o no se encuentra.  |
|  | 4.2. Mensaje en pantalla "Por favor digite la placa de nuevo". |
|  | 4.3. Volver a la pantalla de retirar cupo. |
| 5. La fecha y hora de ingreso no coinciden. | 5.1. La fecha y hora están mal digitadas. |
|  | 5.2. Mensaje en pantalla "Por favor digite la hora y fecha de nuevo". |
|  | 5.3. Volver a la pantalla de retirar cupo. |