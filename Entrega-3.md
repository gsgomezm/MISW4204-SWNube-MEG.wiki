# Documentación

## Arquitectura de la aplicación

La arquitectura de la aplicación es un estilo de capas, donde la capa Web tiene la `API` y la `Vista` de la aplicación, en la capa lógica se encuentran los componentes que efectúa el procesamiento del video, es decir el `Worker` y la `Cola`, además de un `Bucket` que permite almacenar los videos descargados y procesados por el `Worker`. Finalmente, en la capa de datos se encuentra la base de datos de la plataforma a la cual acceden la `API` y el `Worker` respectivamente.

### Diagrama de componentes

A continuación, se muestra el diagrama de componentes de la aplicación:

![diagramaComponentes](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/919d9a70-eea5-4bb3-b17a-1f410785648c)

### Diagrama de dominio

A continuación, se muestra el diagrama de dominio de la aplicación, el cual cuenta con dos entidades, la primera `User` y la segunda `Video`, con una relación de uno a muchos y que a su vez representan las `Task` o tareas que se crean en la aplicación relacionadas al procesamiento de los videos:

![diagramaDominio](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/99217064-00bd-496a-8923-9944727ef198)

### Diagrama de despliegue

En el diagrama de despliegue se puede observar que se cuenta con un nodo que contiene el `Balanceador de Carga HTTP` de GCP. Para los componentes del `API`, `Worker` y `Cola` se cuenta con un nodo o servidor GCP E2 micro. La base de datos se encuentra en su propia instancia GCP optimizada para almacenamiento y bases de datos relacionales. Finalmente, se tiene un `Bucket` en Cloud Storage llamado `FPVVideos` para el almacenamiento de los videos descargados y procesados, el cual es utilizado por el `Woker` de la aplicación.

![diagramaDespliegue](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/14937f62-11cb-4b08-a2e8-d1d0aad7fd6e)

## Arquitectura GCP (Google Cloud Platform)

A continuación, se muestra la arquitectura implementada con los servicios de GCP:

![arquitecturaGCP](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/dc97d21f-4898-4216-afff-29f0dc5bcc3b)

### Descripción de los componentes:

Se propone una arquitectura, utilizando Google Cloud Platform (GCP), compuesta por un `Balanceador de carga HTTPS`, un `Grupo de instancias de Compute Engine para la API`, una `Instancia de Compute Engine` para el `Worker` y la `Cola`, un `Bucket` en Cloud Storage para almacenar los videos y una instancia de servidor de base de datos SQL Cloud con una `Base de datos relacional Postgres` para almacenar la información de los videos y usuarios de la plataforma.  Estos componentes se encuentran ubicados en la región de Iowa, debido a sus ventajas en términos de costo y emisiones de carbono.

### Selección de la región

La región de Iowa (us-central1) fue seleccionada por las siguientes razones:
Costo: Iowa es una de las regiones de GCP más económicas, lo que la convierte en una opción atractiva para reducir los costos operativos.
Emisiones de carbono: Iowa tiene una de las huellas de carbono más bajas de todas las regiones de GCP, lo que la convierte en una opción más sostenible.

### Balanceador de carga

Este balanceador de carga será utilizado por el grupo de instancias del servidor o máquina virtual de la API.

#### Características

* Tipo: HTTP
* Alcance: regional, ya que todos los componentes de la arquitectura serán desplegados en una misma región.
* Número de reglas de reenvío: 10 reglas
* Cantidad de datos entrantes: 10 GB por mes.
* Cantidad de datos salientes: 5 GB por mes.
* Número de instancias proxies: 1. Aproximadamente, cada proxy puede procesar 18 GB por segundo y 1.400 solicitudes HTTP.
* Número de datos procesados: 10 GB al mes.

### Servidor (VM) API - Grupo de instancias

Esta instancia corresponde a la plantilla del grupo de instancias que tiene el balanceador de carga para distribuir el tráfico. Cada instancia puede soportar 8 peticiones concurrentes. Cuando el número de peticiones concurrentes llegue a 7, se levantará la siguiente instancia del grupo. El número máximo de instancias en el grupo será de 2, lo que significa que la arquitectura podrá soportar un máximo de 16 clientes concurrentes.

#### Características

* Tipo de máquina: e2-micro
* vCPUs: 2
* RAM: 1 GB

### Servidor (VM) Worker y Cola

Esta instancia ejecuta el `Worker` y la `Cola` para el procesamiento de los videos. a la plantilla del grupo de instancias que tendrá el balanceador de carga para distribuir el tráfico.

#### Características

* Tipo de máquina: e2-micro
* vCPUs: 2
* RAM: 4 GB

### Cloud storage

Contiene un `Bucket` estándar para el almacenamiento de los archivos que se descargan y procesan en la plataforma.

#### Características

* Tipo de ubicación: regional.
* Clase almacenamiento: estándar, será utilizado para los datos a los que se accede con frecuencia (datos “activos”) como los videos.
* Cantidad total de almacenamiento: 250 GB.
* Cantidad de recuperación de datos: 100 GB.
* Datos transferidos entre los servicios de GCP: 100 GB.
* Región de origen: Latinoamérica.
* Región de destino: Latinoamérica.

### Cloud SQL

Es un servicio de bases de datos relacional totalmente administrado en GCP. Se utilizará este servicio para almacenar información de la plataforma en una base de datos relacional Postgres:

**Características**
* Tipo: Postgress.
* Edición Cloud SQL: empresarial.
* Número de instancias: 1 instancia.
* vCPUs: 4.
* Memoria: 40 GB.
* Almacenamiento: 100 GB.

## Monitoring

Se está utilizando el servicio de Monitoring transversalmente en todos los componentes de la arquitectura, con la el objetivo de identificar picos de tráfico alto, gestionar y tener un mayor control de los recursos, crear alarmas y notificaciones e identificar patrones que permitan reducir costos de la operación.

Se construyó un dashboard personalizado para poder visualizar paralelamente tanto los servidores de Compute Engine y la base de datos.

![dashboardMonitoring](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/9322bc51-697d-4ab1-b9ce-2e18d15ebe53)

Las métricas utilizadas son las siguientes:

**Compute Engine - VM/Servidores**
* Utilización de la CPU para el grupo de instancias de la `API` y el servidor donde se encuentra desplegado el `Worker` y la `Cola`.
* Conteo de número de solicitudes al Backend

**Cloud SQL - Base de datos**
* Uso de memoria
* Utilización de la memoria
* Uso de la CPU
* Escritura y lectura del disco

# Pruebas de Carga

## Plan de pruebas y análisis de capacidad:

En el siguiente documento se encuentra el plan de pruebas de carga y análisis de capacidada efectuado para la aplicación y la arquitectura implementada en GCP:

* [Plan de pruebas y análisis de capacidad.pdf](https://github.com/gsgomezm/MISW4204-SWNube-MEG/files/15214149/Plan.y.analisis.de.capacidad.pdf)

## Resultados:

* 
[Objetivos plan de pruebas.pdf](https://github.com/gsgomezm/MISW4204-SWNube-MEG/files/15215685/Objetivos.plan.de.pruebas.pdf)


# Uso de la plataforma

## Tutorial de uso

https://youtu.be/tLMzPjJxjsI

## Videos de prueba

* https://videos.pexels.com/video-files/3209828/3209828-uhd_3840_2160_25fps.mp4
* https://sample-videos.com/video321/mp4/720/big_buck_bunny_720p_20mb.mp4
* https://sample-videos.com/video321/mp4/480/big_buck_bunny_480p_30mb.mp4

## Recomendaciones importantes

El campo filename en el body del request del método que crea una tarea `POST task` (realiza la carga y procesamiento del video) debe estar en el siguiente formato y ser un video .mp4:

"filename":"https://file-examples.com/wp-content/storage/2017/04/file_example_MP4_480_1_5MG.mp4"

# Sustentación de la entrega

En el siguiente video se encuentra la sustentación de la entrega:
* https://youtu.be/g1qxvu7PwqQ

La presentación puede ser visualizada en el siguiente documento:
* [Sustentación Entrega 3.pptx](https://github.com/gsgomezm/MISW4204-SWNube-MEG/files/15215401/Sustentacion.Entrega.3.pptx)

