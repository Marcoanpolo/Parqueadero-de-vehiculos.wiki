### Almacenar un vehiculo
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MarcoanPolo - 17/03/2022 |
| Nombre | Registrar salida y entrada de un  parqueadero|
| Descripción | Llevar el registro de la salida y entrada de un parqueadero, tomando la placa, la hora de ingreso y salida y la identificación del conductor, para sacar el vehículo se requerirá la placa del vehículo. |
| Datos entrada| Identificación del conductor, Placa, Hora de entrada y Hora de salida |
| Datos salida| Cupo libre y Cupo lleno |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupparqueadero](https://user-images.githubusercontent.com/101824332/160666532-09d940c5-3848-42dd-ae9a-68fb39cba93c.png)|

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
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de generar cupo

—----------------------------- - *-- - - - - - 

