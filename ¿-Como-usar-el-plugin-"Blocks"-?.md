Si desea usar el plugin en su propio proyecto únicamente copie la carpeta **"block"** que se encuentra dentro en la ruta **"res://addons/"** del proyecto de prueba , a la carpeta **"addons"** de su proyecto .

Una vez con el plugin en su proyecto , proceda a activarlo , para ello vaya a **"Proyecto/Configuración del Proyecto/Plugins/"** y actívelo .

## Introducción al plugin
### Nodos :
El plugin agrega un único nodo llamado **"Blocks"** , que hereda de **Node2D** .
Al agregar el nodo "Blocks" , podrá ver que en su inspector respectivo al Nodo la propiedad "Behavior" el cual corresponde a todo lo relacionado con el tipo de comportamiento que tendrá el Bloque que desea crear ; en el cual podrás encontrarlas próximas sub-propiedades : 

![Captura](https://user-images.githubusercontent.com/126920515/222941741-7d4dfca1-a871-4cb6-b1ad-79ab7196fe1a.PNG)

- Imgs Size : Acá deberá colocar la resolución de los sprites de sus bloques (Es recomendable que use tamaños de imagen cuadras) . A pesar de que su nombre haga alusión a el tamaño de las imágenes , el valor de esta propiedad también será la utilizada para el tamaño de las colisiones .

- Mode : Esta sub-propiedad puede tomar tres valores , "Simple", "Automatic Simple" y "Automatic Complex" . Funcionara perfecto si deseas que se realicen uniones con dimensiones mayores a 2x2 , en unidades de tu bloque .
- - Simple : En este modo , únicamente necesitaras tener una imagen , pues no tendrá algún tipo de comportamiento mas que simplemente mostrar la imagen cargada . Los siguientes modos solo agregaran mayor personalización a la forma en la que interactúan tus bloques .
- - Automatic Simple : Como su nombre lo dice , este modo otorgara una "Unión" automática como comportamiento al colocar unos bloques junto a otros , para este modo necesitaras colocar cuatro imágenes , una para cuando el bloque este solo , una arista , un vértice , y un centro .
- - Automatic Complex : Este modo otorga el mismo comportamiento que el modo anterior a tu bloque , con la diferencia que esta vez deberás ingresar 10 imágenes , una para cuando el bloque se encuentre solo , una para cada arista , una para cada vértice y un centro . Este modo te permite agregar mas personalización a tu bloque . 
- Lines Mode : Si estas teniendo problemas al querer generar uniones con dimensiones de 1xX entre tus bloques , esta es la propiedad que deberás activar , pues se encargara de que ello sea posible .
- - Simple Lines : En este modo solo necesitaras dos imágenes , una para el borde de las conexiones 1xX , y otra para el resto del cuerpo de la conexión . 
- - Complex Lines : Este modo , a diferencia del anterior , agrega la opción de poder agregar una imagen personalizada para cada extremo de tus conexiones 1xX .

Debajo de la sección "Behavior" del nodo , tendrá las secciones "Body Textures" y "Lines Textures" . Estas dos secciones será donde agregaras las imágenes dependiendo de la configuración que elegiste en la sección anterior (Behavior) . En el apartado "Body Textures" tendrás tres sub-secciones y en el apartado "Lines Textures" dos sub-secciones , cada una en relacion a su modo correspondiente de la propiedad "Mode" de la sección "Behavior" . No es necesario que completes todos los campos , solo deberás colocar imágenes en las secciones correspondientes dependiendo la configuración que le diste a tu bloque inicialmente en sección "Behavior" .

Por último , tienes la propiedad "Destroy To Click" , la cual es activable . Si esta activa el bloque se podrá eliminar al darle click derecho encima de el .

Eso seria todo hasta el momento , si usas el plugin puedes darme créditos mencionándome como creador del plugin con el seudónimo de "NNATO" , gracias por usar el plugin .

