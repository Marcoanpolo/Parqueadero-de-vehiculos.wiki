### Calcular y mostrar
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MarcoanPolo - 17/03/2022 |
| Nombre | Mostrar el precio a pagar|
| Descripción | La aplicación al finalizar mostrara el precio a pagar por el uso del parqueadero, dependiendo del tiempo que estuvo el vehículo dentro del parqueadero, para esto usara la hora de ingreso y salida. |
| Datos entrada| Hora de salida |
| Datos salida| Tiempo dentro del parqueadero, precio proporcional al tiempo|
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupparqueadero](|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar hora de salida y placa|  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Calcular el tiempo que estuvo el vehículo|
| | 4. Hacer la conversión de tiempo a dinero según el precio por hora|
| | 5. Generar el mensaje de tiemp|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de generar cupo