## ¿Qué son los Virtual Threads?

Los *Virtual Threads* son una nueva forma de manejar concurrencia en Java. A diferencia de los *threads* tradicionales (también llamados *platform threads*), los *virtual threads* son hilos livianos gestionados directamente por la JVM, lo que permite crear una gran cantidad de ellos sin sobrecargar el sistema operativo.

Esta tecnología fue introducida como parte del *Proyecto Loom* y tiene como objetivo mejorar la escalabilidad y la simplicidad en el manejo de tareas concurrentes, especialmente en aplicaciones que requieren alta concurrencia y mucho IO.
