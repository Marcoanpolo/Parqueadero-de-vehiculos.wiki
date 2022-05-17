### Almacenar un vehiculo
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MarcoanPolo - 17/03/2022 |
| Nombre | Registrar la entrada de un vehículo de un parqueadero|
| Descripción | Llevar el registro de la entrada de un parqueadero, tomando la placa, la fecha y hora de ingreso y la identificación del conductor, será guardado el cupo en el parqueadero (Con un máximo de 20 cupos). |
| Datos entrada| Identificación del conductor, Placa y Hora de entrada|
| Datos salida| Cupo lleno |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|https://github.com/Marcoanpolo/Parqueadero-de-vehiculos/wiki/_new
| Postcondiciones | N/A |
| Mockup| ![mockupparqueadero](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#G1beN5YfNS4Mn0sUUOK1y_uy06EuvuCu7i)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la placa mayor que 0|
| | 4. Validar si la placa esta o no guardada|
| | 5. Generar el mensaje de cupo disponible u ocupado|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de generar cupo
| 4. La placa no es coherente | 4.1. No almaceno|
|  | 4.2. Mensaje en pantalla "Placa invalida"|
|  | 4.3. Volver a la pantalla de generar cupo