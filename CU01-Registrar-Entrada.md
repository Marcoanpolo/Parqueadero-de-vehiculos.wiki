## Almacenar un vehiculo
## Identificación

| Campo | Información |
| -----| ---- |
| Autor | MarcoanPolo - 17/03/2022 |
| Nombre | Registrar la entrada del vehiculó|
| Descripción | Llevar el registro de la entrada de un vehiculó al parqueadero, tomando la placa, la fecha y hora de ingreso y la identificación del conductor, será guardado el cupo en el parqueadero (Con un máximo de 20 cupos). |
| Datos entrada| Identificación del conductor, Placa y Hora de entrada. |
| Datos salida| Cupo registrado, cupos disponibles. |
| Actor | Usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A|https://github.com/Marcoanpolo/Parqueadero-de-vehiculos/wiki/_new
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101824332/169351779-5cdc1f47-721d-4496-a92a-5824b76e0ebc.png) |

## Flujo

| Actor | Sistema |
| -----| ---- |
| 1. Registrar los datos entrada. |  |
| 2. Hacer click sobre botón "Guardar". | 3. Validar que los datos no estén vacíos. |
| | 4. Validar que la placa mayor que 0. |
| | 4. Validar si la placa esta o no guardada. |
| | 5. Validar que la fecha y hora sean coherentes. |
| | 6. Guardar la fecha, hora y placa en el sistema. |
| | 7. Generar el mensaje de cupo disponible u ocupado. |

## Excepciones

| Paso | Solución |
| -----| ---- |
| 3. Los datos no son vacíos. | 3.1. No almaceno. |
|  | 3.2. Mensaje en pantalla "Datos vacíos". |
|  | 3.3. Volver a la pantalla de generar cupo. |
| 4. La placa no es valida. | 4.1. La placa esta mal escrita. |
|  | 4.2. Mensaje en pantalla "Por favor digite la placa de nuevo". |
|  | 4.3. Volver a la pantalla de generar cupo. |
| 5. La fecha y hora de ingreso no coinciden. | 5.1. La fecha y hora están mal digitadas. |
|  | 5.2. Mensaje en pantalla "Por favor digite la hora y fecha de nuevo". |
|  | 5.3. Volver a la pantalla de generar cupo. |