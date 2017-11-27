**Bienvenido a la wiki de blur-paralelización!**

En este repositorio se encuentran diferentes métodos de paralelización aplicados al método de desenfoque blur para imágenes, se explican diferencias entre los métodos Posix, OpenMp y CUDA, así como conveniencia a la hora de implementación de la computación paralela en problemas similares.

El efecto blur es el desenfoque en una imágen, dando la apariencia de estar borrosa en un porcentaje dado. El algoritmo implementado para dicho efecto se basa en tomar el valor promedio de los píxeles que rodean a un píxel seleccionado, y el valor del píxel seleccionado es modificado por dicho promedio, de tal forma que el efecto borroso sea creado. El porcentaje de desenfoque para esta representación se maneja teniendo en cuenta el tamaño de un kernel, que es de ayuda para recorrer la imagen y sacar los promedios, a mayor tamaño de kernel se toma una cantidad mayor de valores que se traduce en un mayor desenfoque. 

Por ejemplo en la siguiente imagen se observa un desenfoque con un kernel = 15
![blur a imagen de 4k](https://github.com/anmmunozme/blur-paralelizacion/blob/master/2%20openpm%20-%20cuda/cuda/b-imagen4k.jpg)

Los métodos de paralelización permiten que se ejecuten instrucciones de forma simultánea, ahorrando tiempo y dividiendo un programa complejo y grande en trozos para que resulte más sencillo de abordar. La implementación de esto se hace mediante el uso de hilos. 


