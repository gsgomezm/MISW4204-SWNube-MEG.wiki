# Documentación

## Arquitectura

La arquitectura es un estilo de capas la capa Web tiene el API y la Vista de la aplicación, en la capa lógica se encuentran los componentes que efectuan el procesamiento del video, es decir el worker y la cola, además de un servidor que permite compartir los archivos entre la cola y el worker. Finalmente, en la capa de datos se encuentra la base de datos de la plataforma a la cual acceden el API y el Worker respectivamente.


### Diagrama de componentes

A continuación, se muestra el diagrama de componenetes de la aplicación:

![diagrama_componentes vpd](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/0b2daa91-082e-4279-9d61-8e2d150a6b12)

### Diagrama de dominio

A continuación, se muestra el diagrama de dominio de la aplicación, el cual cuenta con dos entidades, la primera `User` y la segunda `Video`, con una relación de uno a muchos y que a su vez reprensentan las Task o tareas que se crean en la aplicación relacionadas al procesamiento de los videos:

![diagrama_dominio vpd](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/99217064-00bd-496a-8923-9944727ef198)

### Diagrama de despliegue

En el diagrama de despliegue se puede observar que para los componentes del `API`, `Worker`, `Cola` y `NFS` se cuenta con un nodo o servidor GCP E2 micro. La base de datos se encuentra en su propia instancia GCP optimizada para almacenamiento y bases de datos relacionales.

![diagrama_despliegue vpd](https://github.com/gsgomezm/MISW4204-SWNube-MEG/assets/142353132/835bdb7f-cc0a-4ef3-9478-db4a42b7bff9)

# Pruebas de carga
Documento de plan de pruebas y análisis de resultados

[Objetivos plan de pruebas y resultados.pdf](https://github.com/gsgomezm/MISW4204-SWNube-MEG/files/15056309/Objetivos.plan.de.pruebas.y.resultados.pdf)


# Uso de la plataforma

## Tutorial de uso

Semana 1:https://youtu.be/2Qf99TwJxe4 

Semana 2:https://youtu.be/tLMzPjJxjsI


## Videos de prueba

* https://videos.pexels.com/video-files/3209828/3209828-uhd_3840_2160_25fps.mp4
* https://sample-videos.com/video321/mp4/720/big_buck_bunny_720p_20mb.mp4
* https://sample-videos.com/video321/mp4/480/big_buck_bunny_480p_30mb.mp4

## Recomendaciones importantes
El campo filename en el body del request del método que crea una tarea `POST task` (realiza la carga y procesamiento del video) debe estar en el siguiente formato y ser un video .mp4:

"filename":"https://file-examples.com/wp-content/storage/2017/04/file_example_MP4_480_1_5MG.mp4"