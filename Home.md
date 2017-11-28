Bienvenido a la wiki de blur-paralelización!

# Paralelización al efecto blur

En este repositorio se encuentran diferentes métodos de paralelización aplicados al método de desenfoque blur para imágenes, se explican diferencias entre los métodos Posix, OpenMp y CUDA, así como conveniencia a la hora de implementación de la computación paralela en problemas similares.

El efecto blur es el desenfoque en una imágen, dando la apariencia de estar borrosa en un porcentaje dado. El algoritmo implementado para dicho efecto se basa en tomar el valor promedio de los píxeles que rodean a un píxel seleccionado, y el valor del píxel seleccionado es modificado por dicho promedio, de tal forma que el efecto borroso sea creado. El porcentaje de desenfoque para esta representación se maneja teniendo en cuenta el tamaño de un kernel, que es de ayuda para recorrer la imagen y sacar los promedios, a mayor tamaño de kernel se toma una cantidad mayor de valores que se traduce en un mayor desenfoque. 

Por ejemplo en la siguiente imagen se observa un desenfoque con un kernel = 15
![blur a imagen de 4k](https://github.com/anmmunozme/blur-paralelizacion/blob/master/2%20openpm%20-%20cuda/cuda/b-imagen4k.jpg)

Los modelos de paralelización permiten que se ejecuten instrucciones de forma simultánea, ahorrando tiempo, dividiendo un programa complejo y grande en trozos para que resulte más sencillo de abordar. Para el caso de la imagen, su tamaño se divide en partes iguales y en cada trozo se calcula el promedio de los píxeles mediante el kernel que los recorre de manera simultánea. **Los hilos** ayudan a realizar esto, son procesos ligeros o subprocesos que se encargan de cada parte de la imagen y comparten recursos, por ejemplo, si se tiene una imagen de 1000 pixeles y se quiere implementar 2 hilos para reducir el tiempo casi en la mitad, el primero se encarga del pixel 0 al 500 y el segundo hilo del 501 al píxel 1000 de manera aproximada.

Existen varias maneras o modelos de paralelizar, la primera aproximación presentada es implementar **hilos POSIX** donde estas unidades comparten segmentos de memoria de datos y otros recursos, para esta implementación se utilizaron los siguientes metodos:
* `pthread_create`:  para la creacion ya que estos hilos necesitan ser creados uno por cada trozo a donde se van a asignar
* `pthreadjoin`: así mismo deben ser sincronizados y unidos ya que no todos los hilos van a terminar al tiempo, esto significa que a medida que van terminando deben esperar a que los otros también finalicen.

La segunda aproximación es implementar **OpenMp**, que es una API basada en hilos para la programación multiproceso de memoria compartida donde la paralelización se hace mediante el uso de un modelo PARALLEL y END PARALLEL. El soporte para OpenMP es actualmente disponible en compiladores de C/C++ y también en numerosos sistemas operativos, incluyendo Microsoft Windows, Linux y OS X.

OpenMP funciona como un set de directivas establecidas dadas al programador que instruye al compilador cómo una sección de un código puede ser multihilo. De esta forma, compiladores que no soportan OpenMP pueden automáticamente ignorar sus directivas y correr el programa de forma normal. Sin embargo, si esto ocurre, no se genera ningún tipo de optimización automática en el código.

Para este caso una directiva utilizada fue:
* #pragma omp `parallel` [clausula]: Esta directiva nos indica que la parte de código que la comprende puede ser ejecutada por varios hilos. Se crea una tarea implícita para cada hilo perteneciente al equipo de hilos creado por el parallel.

![funcionamiento openmp](https://github.com/anmmunozme/blur-paralelizacion/blob/master/2%20openpm%20-%20cuda/openmp/Fork_join.png)
> Esta imagen ilustra el funcionamiento donde tres regiones del programa permiten la ejecución paralela de los bloques de diferentes colores. La ejecución secuencial se muestra en la parte superior, mientras que su ejecución equivalente, la paralelización en OpenMP donde la ejecución procede de izquierda a derecha se encuentra en la parte inferior. Inicialmente, la aplicación comienza con un único hilo (hilo maestro). Cuando en la ejecución se encuentra una región paralela de código, el hilo maestro crea nuevos hilos paralelos. Al finalizar los hilos la región paralela, se sincronizan y se vuelven a un único hilo.

Debido a que el API de OpenMP es independiente a la máquina o sistema operativo, el código bien escrito puede ser fácilmente re compilado y ejecutado en otra plataforma. Una aplicación de OpenMP siempre comienza con un hilo inicial de control, llamado el master thread, que existe mientras el programa exista. A partir de este se generan los hilos de ejecución de contexto, que permiten la optimización del programa.

La tercera aproximación de procesamiento paralelo es aquel que es implementado en unidades de procesamiento grafico (GPU). Tradicionalmente, las gpu han sido designadas para realizar tipos de cálculos muy específicos como lo son los cálculos de texturas o objetos geométricos primitivos. Sin embargo, es posible utilizar toda esa capacidad de procesamiento para la computación paralela, dando paso así al lenguaje CUDA.

**CUDA** (Arquitectura Unificada de Dispositivos de Cómputo) es una arquitectura de cálculo paralelo de NVIDIA que aprovecha la gran potencia de la GPU para proporcionar un incremento extraordinario del rendimiento del sistema, disponible en las tarjetas gráficas NVIDIA. 

La computación por medio de GPU con CUDA permite que los programadores tengan acceso a computación paralela por un bajo precio y una fácil implementación permitiendo usar una variación del lenguaje de programación C para codificar algoritmos en GPU de nVidia. La computación paralela por medio de CUDA permite realizar cálculos pequeños en cada uno de los CUDA cores para aumentar el procesamiento paralelo y así mejorar los resultados del programa evaluado. En casos específicos como este, es la aproximación más adecuada para solucionar el problema con computación paralela.

El código utilizado CUDA es:
* ` __global__ `: es una función para definir el kernel, la cual al ejecutarse lo hará en N distintos hilos en lugar de en secuencial, se llama desde el codigo del host.
* `cudaMalloc()`: esta función asigna la memoria para una variable dada en la memoria global del dispositivo.
* `cudaFree()`: esta función libera la memoria de la variable en la memoria global del dispositivo.
* `cudaMemCpy()`: esta función copia la información de la memoria del host a la memoria del dispositivo o viceversa dependiendo de sus parámetros. 
* `cudaMemcpyHostToDevice, cudaMemcpyDeviceToHost` : estos parametros indican el sentido en el que se copian los datos.
* `blockDim.x `: esta variable contiene la cantidad de hilos que se ejecutarán en un bloque.
* `blockIdx.x`: esta variable maneja el índice de cada bloque de un arreglo.
* `threadIdx.x`: esta variable contiene el índice del hilo en un bloque.






