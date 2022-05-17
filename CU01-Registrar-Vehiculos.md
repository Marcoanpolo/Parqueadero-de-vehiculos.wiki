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
| Mockup| ![mockupparqueadero](<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;app.diagrams.net\&quot; modified=\&quot;2022-05-17T17:09:18.000Z\&quot; agent=\&quot;5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/101.0.4951.67 Safari/537.36\&quot; etag=\&quot;A-ViZU6Nl9a3vzxNrwoO\&quot; version=\&quot;18.0.6\&quot; type=\&quot;google\&quot;&gt;&lt;diagram id=\&quot;C5RBs43oDa-KdzZeNtuy\&quot; name=\&quot;Page-1\&quot;&gt;vVbZctowFP0az7QPzNiWbcoji0No06RsIdM3YctLkS0iRIF+fSUkecHMtGTi8IJ0dH2lc+7RtQ0wzI5jCrfJdxIibNhmeDTAyLBty/Ns/ieQk0S6PUcCMU1DFVQC8/QPUqCp0H0aol0tkBGCWbqtgwHJcxSwGgYpJYd6WERwfdctjFEDmAcQN9FVGrJEol/sbonfozRO9M6W15MrGdTBiskugSE5VCDgG2BICWFylB2HCAvxtC6ryWmFHzbe+Ot09wqXg2+Lx+eOTHZ3yyMFBYpy9ubUeTj/5byM2OQRTs39T/fFTFBHc/sN8V4Jpsiyk1aQkn0eIpHFNMDgkKQMzbcwEKsH7hmOJSzDfGbx4W6DWJCo2EIxMVEbIcrQ8aI0/+BlFWJzlyKSIUZP/DmdxVSGVAYFitKhrLanaSaVShcOhcphcZG6VJEPlJC3iGrdIqr1VlGtNkUFdVHdpqiud0VUq9uaqPYVUT3MhFKAj2J2lkMiEeHcRU/BhJ5jvdc9kQHANLtRFFWhSl00KBJ0dudm1ucBlrs9ytA1DDbxuXgdlV2s03j9yXZdw+bczOrgszxUsZU85o/+bLr0+yN/9qRPzDWRh64T4XCV3YWJeNHZhVMYJRs0VLxzkiNBJsX4AoI4jXM+DbhJEMcHwkIp75p9tZClYSi2uWrNtlxn696rXOc1XWf3rrjOac10oGG6mT+ezBez/kyXaE11fZ79+8lw+fD0jh20NaW1ZCf92nMbUlvuh0rtXJF6MfkoocXlGxbtAlgj4LrdxoUKUQT3ssNU7hSPvzv/OB5TGKaozKXuW1t1dLz/qKPzPnXk0/Jj57xW+WQE/l8=&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div>
<script type="text/javascript" src="https://viewer.diagrams.net/js/viewer-static.min.js"></script>)|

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