# Diseño de un HMI para el sistema.

2.1. Introducción.
Esta sección tiene como propósito explicar el proceso de creación y de diseño una human-machine interface en Codesys para el sistema. A lo largo esta sección se abordará:
1. Transformación del circuito lógico digital a Ladder en Codesys.
2. Creación de una HMI en Codesys nutrida. 
3. Validación de la HMI del sistema. 
4. Consideraciones y decisiones de diseño.

Así como todas las referencias y diagramas necesarios para explicar de la mejor manera los puntos anteriores.
2.2. Circuito Ladder.
Una **Interfaz Hombre-Máquina (HMI)** es un sistema que permite la interacción entre operadores humanos y dispositivos industriales, facilitando la visualización, monitoreo y control de procesos en tiempo real. Esta interfaz integra elementos gráficos (como pantallas táctiles, indicadores y botones) para representar estados del sistema, alarmas y datos críticos, optimizando la toma de decisiones [5].

Para iniciar con el proceso de creación del HMI es necesario transformar el circuito lógico del punto anterior (Imagén 2) en un circuito equivalente en Ladder en Codesys, para realizar este proceso se siguió una lógica sencilla donde [6]:
#### **Lógica de traducción:**  
1. **Compuertas AND → Contactos en serie:**  
   - Cada término AND en las ecuaciones booleanas se representa con contactos normalmente abiertos (NO) en serie.  
   - Ejemplo: `H1 = B1 · B2 · ¬B3` se convierte en:  
     ```
     ----[B1]----[B2]----[/B3]----(H1)  
     ```

2. **Compuertas OR → Ramas paralelas:**  
   - Cada término OR se traduce a ramas paralelas en el mismo rung.  
   - Ejemplo: `H5 = (¬B1 · B2) + (¬B2 · B3)` se representa como:  
     ```
     ----[/B1]----[B2]----(H5)  
     ----[/B2]----[B3]----  
     ```

3. **NOT → Contactos normalmente cerrados (NC):**  
   - Las negaciones (`¬B1`, `¬B2`, etc.) se implementan con contactos NC en Ladder.  

#### **Ejemplo práctico para H5 (Error):**  
**Ecuación simplificada:**  
`H5 = (¬B1 · B2) + (¬B2 · B3)`  

**Diagrama Ladder en CODESYS:**  
```ladder
   +----+       +----+       +----+  
   | /B1|-------| B2 |-|-----( H5 )  
   +----+       +----+ |     +----+  
   +----+       +----+ |
   | /B2|-------| B3 | |
   +----+       +----+  

```
Dando como resultado el siguiente diagrama Ladder:

![Ladder Codesys](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/5ad368b83565cda42ab4f303a5db462f2311e9a9/ladderCodesys.png)

[Imagen 3. Ladder Codesys]

Óbviese por el momento los bloques MOVE, estos serán explicados en el siguiente punto. 

2.3. Creación HMI en Codesys.
Tras realizar el diagrama Ladder y asignar las variables correctas en cada contacto y bobina, ya se puede crear una visualizaciónc(HMI) del proceso con text labels y fields, botones y luces, barras de progreso, etc este proceso de muestra a continuación. 
2.3.1. Botones/Switches.
Para esta parte es tan sencillo como relacionar los inputs/contactos (B1, B2, B3) con cada uno de sus correspondientes switches, esto permitirá crear un sistema funcional de switches a los que reaccionará el circuito Ladder. Un ejemplo de implementación se muestra a continuación para B1. 

![Switch](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/b031030c20c2e3383b67407528b2d0ca096cdd54/Switches.png)

[Imagén 4. Switch Codesys]

2.3.2. Indicadores de nivel con Luz.
Para crear indicadores de luz del nivel del tanque solamente es necesario asociar cada output/bobina (H1...H5) con una luz de Codesys, esto permitirá visualizar los outputs del circuito Ladder en cada situación de uso del sistema. Un ejemplo de implementación se muestra para H!.

![Luz](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/b031030c20c2e3383b67407528b2d0ca096cdd54/Luces.png)

[Imagen 5. Luz Codesys]

2.3.3 Texto dinámico sobre el estado del sistema.
También se pueden agregar textos dinámicos que muestren en qué estado está el sistema, para ello se usó una lista dinámica y un text field con su opción de lista dinámica. Para ello fue necesario crear un nuevo objeto de lista dinámica que contiene un índice y un valor como se muestra a continuación: 

![Lista](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/b031030c20c2e3383b67407528b2d0ca096cdd54/dynamicList.png)

[Imagén 6. Lista dinámica Codesys]

Y el text field pide una lista dinámica y un **índice** como se muestra a continuación:

![Text](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/b031030c20c2e3383b67407528b2d0ca096cdd54/dynamicText.png)

[Imagen 7. Texto dinámico Codesys]

Para lograr crear un índice dinámico se usó el bloqué MOVE que se evidencia en la imagen 3. Este bloque se activa cuando una bobina debe activarse, tiene un numero predefinido que está asociado al incide de la lista dinámica y mueve este número de índice a una variable que después usará el text field para mostrar en texto cada estado correspondiente de manera dinámica. 

2.3.4. Visualización simulada del tanque. 

Para esta visualización se hizo uso del componente de progress bar que recibe un nivel y lo muestra de manera dinámica a través de barras, para este valor se hizo uso del mismo valor del índice como se muestra a continuación.

![Nivel](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/b031030c20c2e3383b67407528b2d0ca096cdd54/barra_progreso.png)

[Imagen 8. Nivel dinámico Codesys]

2.3.5. Niveles lógicos de cada sensor. 

También se agregaron los niveles lógicos de cada sensor en un procedimiento parecido al del texto dinámico para el estado, haciendo uso de los text fields y los valores de cada input/contacto, se pueden mostrar los valores lógicos (0 o 1) de cada sensor de manera dinámica como se muestra a continuación:

![Nivel](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/b031030c20c2e3383b67407528b2d0ca096cdd54/sensor.png)

[Imagen 8. Valor lógico Codesys]

Tras esto, se tiene una HMI muy nutrida y útil para los operarios del tanque químico.

2.4. Validación.

A continuación de muestra un GIF con la validación del correcto funcionamiento de la HMI implementada en Codesys. Se muestran los estados de VACIO, NIVEL BAJO, NIVEL CORRECTO, NIVEL MUY ALTO y ERRORES en ese orden.

![Validación](https://github.com/juangomezru/workshop3-EduenFlorz-JuanGomez/blob/00ad10869ee85dad6849fcd9b4dc9b86613968c7/validacionCoesys.gif)

[Gif 1. Validación Codesys]







