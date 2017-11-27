**Bienvenido a la wiki de blur-paralelización!**

En este repositorio se encuentran diferentes métodos de paralelización aplicados al método de desenfoque blur para imágenes, se explican diferencias entre los métodos Posix, OpenMp y CUDA, así como conveniencia a la hora de implementación de la computación paralela en problemas similares.

El efecto blur es el desenfoque en una imágen, dando la apariencia de estar borrosa en un porcentaje dado. El algoritmo implementado para dicho efecto se basa en tomar el valor promedio de los píxeles que rodean a un píxel seleccionado, y el valor del píxel seleccionado es modificado por dicho promedio, de tal forma que el efecto borroso sea creado. El porcentaje de desenfoque para esta representación se maneja teniendo en cuenta el tamaño de un kernel, que es de ayuda para recorrer la imagen y sacar los promedios, a mayor tamaño de kernel se toma una cantidad mayor de valores que se traduce en un mayor desenfoque. 

Por ejemplo en la siguiente imagen se observa un desenfoque con un kernel = 15
![blur a imagen de 4k](https://github.com/anmmunozme/blur-paralelizacion/blob/master/2%20openpm%20-%20cuda/cuda/b-imagen4k.jpg)

Los modelos de paralelización permiten que se ejecuten instrucciones de forma simultánea, ahorrando tiempo, dividiendo un programa complejo y grande en trozos para que resulte más sencillo de abordar. Para el caso de la imagen, su tamaño se divide en partes iguales y en cada trozo se calcula el promedio de los píxeles mediante el kernel que los recorre de manera simultánea. **Los hilos** ayudan a realizar esto, son procesos ligeros o subprocesos que se encargan de cada parte de la imagen y comparten recursos, por ejemplo, si se tiene una imagen de 1000 pixeles y se quiere implementar 2 hilos para reducir el tiempo casi en la mitad, el primero se encarga del pixel 0 al 500 y el segundo hilo del 501 al píxel 1000 de manera aproximada.

Existen varias maneras o modelos de paralelizar, la primera aproximación presentada es implementar **hilos POSIX** donde estas unidades comparten segmentos de memoria de datos y otros recursos, para esta implementación se utilizaron los siguientes metodos:
* `pthread_create`:  para la creacion ya que estos hilos necesitan ser creados uno por cada trozo a donde se van a asignar
* `pthreadjoin`: así mismo deben ser sincronizados y unidos ya que no todos los hilos van a terminar al tiempo, esto significa que a medida que van terminando deben esperar a que los otros también finalicen.

La segunda aproximación es implementar **OpenMp**, que es una API basada en hilos para la programación multiproceso de memoria compartida donde la paralelización se hace mediante el uso de un modelo PARALLEL y END PARALLEL que. Para la programación multiproceso de memoria compartida en múltiples plataformas






