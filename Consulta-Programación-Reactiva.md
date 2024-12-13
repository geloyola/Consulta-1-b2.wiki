## Manifiesto Reactivo
Los sistemas construidos como Sistemas Reactivos son más flexibles, con bajo acoplamiento y [escalables]. Esto hace que sean más fáciles de desarrollar y abiertos al cambio. Son significativamente más tolerantes y cuando fallan responden con elegancia y no con un desastre. Los Sistemas Reactivos son altamente responsivos, dando a los usuarios un feedback efectivo e interactivo.

Los Sistemas Reactivos son:

#### Responsivos:
El sistema responde a tiempo en la medida de lo posible. La responsividad es la piedra angular de la usabilidad y la utilidad, pero más que esto, responsividad significa que los problemas pueden ser detectados rápidamente y tratados efectivamente.
#### Resilientes:
 El sistema permanece responsivo frente a [fallos]. Esto es aplicable no sólo a sistemas de alta disponibilidad o de misión crítica - cualquier sistema que no sea resiliente dejará de ser responsivo después de un fallo.
#### Elásticos: 
El sistema se mantiene responsivo bajo variaciones en la carga de trabajo. Los Sistemas Reactivos pueden reaccionar a cambios en la frecuencia de peticiones incrementando o reduciendo los [recursos] asignados para servir dichas peticiones.
#### Orientados a Mensajes:
Los Sistemas Reactivos confían en el [intercambio de mensajes][asíncrono]para establecer fronteras entre componentes, lo que asegura bajo acoplamiento, aislamiento y [transparencia de ubicación]. Estas fronteras también proporcionan los medios para delegar [fallos]como mensajes.

## Observer
El patrón Observer se basa en la idea de que un objeto, conocido como el sujeto observable o simplemente sujeto, mantiene una lista de observadores que desean ser informados sobre cualquier cambio en su estado. Cuando el sujeto cambia, notifica a todos los observadores registrados y les proporciona los detalles necesarios para que puedan actualizar su estado o realizar cualquier acción necesaria en función de la notificación recibida.

#### Beneficios del patrón Observer

El patrón Observer ofrece varios beneficios importantes en el desarrollo de software:

Desacoplamiento: los sujetos observables y los observadores están desacoplados, lo que significa que pueden cambiar y evolucionar de forma independiente sin afectarse mutuamente.


Modularidad: puede agregar nuevos observadores sin modificar el código del sujeto observable. Esto facilita la extensibilidad del sistema.
Reutilización de código: los observadores se pueden reutilizar en diferentes contextos, ya que no dependen del sujeto observable específico.

En resumen, el principio de reactividad es un concepto que enfatiza la importancia de construir sistemas que sean capaces de detectar cambios en su entorno y reaccionar ante ellos de manera efectiva y apropiada, con el fin de crear la experiencia de usuario más interactiva y fluida posible.

Por lo tanto, es necesario elegir cuidadosamente el framework que se va a utilizar, en función de las necesidades y los casos de uso. Además, es importante utilizar componentes reutilizables para una mejor organización del código. 