>[!NOTE]
Para animar con CSS, podemos usar transitions o animations. La primera nos sirve para establecer el comportamiento de una propiedad. Ej:
<img width="466" alt="image" src="https://github.com/user-attachments/assets/206ad339-3b37-41de-ad30-52853e2b1960" />

Con la segunda podemos ser mas espcificos y determinar como se va a comportar la animación desde 0 a 100%.

<img width="466" alt="image" src="https://github.com/user-attachments/assets/f4b92a10-ec0c-45a6-a577-c56f67338274" />

>[!NOTE]
Luego tenemos librerias como framer-motion, que nos permiten animar cualquier elmenento del dom de manera fácil. Lo destacable es que podemos usar 2 propiedades particularmente utiles. La primera es la prop `initial`. Esta establece un estado inicial del elemento, análogo al 0% de keyframes, para indicar de donde tiene que partir, hacia donde tiene que finalizar. 
Por otro lado, la prop `exit` es la mas destacable, donde podemos efectuar una animación cuando el elemento sale del dom. Esto no es posible hacerlo solo con css, ya que cuando sacamos un elemento del dom, React lo saca de una, y no hay animación posible. Framer-motion ofrece un componente wrapper, donde podemos envolver al componente que tiene la prop de exit, y si la tiene, antes de remover el elemento, se encarga de ejecutar la animación primero. 

<img width="459" alt="image" src="https://github.com/user-attachments/assets/78a7a499-9671-4cbf-96eb-f596bcff884b" />
<img width="502" alt="image" src="https://github.com/user-attachments/assets/358ebe6d-d0c7-4011-9b41-f77e86f1ed6d" />

***


<img width="364" alt="image" src="https://github.com/user-attachments/assets/d83c54e3-8ca1-493b-bd1a-ed2010ae52c5" />

>[!NOTE]
Otras opciones que nos ofrece la libreria, son props especiales como `while`, que nos permite ejecutar animaciones mientras algun evento sucede. En este ejemplo, mientras el user hace hover sobre el btn. 


***
<img width="459" alt="image" src="https://github.com/user-attachments/assets/ad06f18f-5fd4-41be-9dd3-be5326a3c1c6" />

>[!NOTE]
Otra cosa que podemos hacer es establecer variables para ser reutilizadas en componentes anidados. Esto lo hacemos con `variants` , que nos permite reutilizar esas variables para no tener que redefinir las props. 


***

<img width="412" alt="image" src="https://github.com/user-attachments/assets/09f6fb72-e13f-43ba-8ffb-516788a9bbe5" />

>[!NOTE]
Al momento de mostrar elementos de una lista, tenemos una opción útil llamada `staggerChildren` en transition, que nos permite establecer un delay al momento de aparecer los `li` de la lista.  

![staggerList](https://github.com/user-attachments/assets/599252bb-2068-4a62-bd95-6ce14b99995a)

***

<img width="285" alt="image" src="https://github.com/user-attachments/assets/4d36fe04-cb14-455d-9b46-ef86ab5a6d55" />
<img width="485" alt="image" src="https://github.com/user-attachments/assets/ed449d52-c6d4-4f0b-9738-9e39c952a4dc" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/19ae3b64-c9e8-4800-8ffa-8ade55ac685c" />

>[!NOTE]
También podemos setear animaciones de manera imperativa. Debemos importar el hook `useAnimate`, que devuelve `scope` y `animate`. Scope sera el ref, que debemos pasarle al elemento que queremos targetear. `Animate` es la funcion donde pasamos las animaciones que queremos que esos ref tengan, con sus propiedades. 

***

![image](https://github.com/user-attachments/assets/90144569-1fd1-4abe-a1b3-c80e3d16ca5d)

>[!NOTE]
Motion tiene otra prop, llamada layout. Cuando seteamos esta prop, los elementos que aparezcan o desaparezcan lo haran de manera suave, y no desapareciendo de golpe. 

![Grabación de pantalla 2025-03-20 a la(s) 7 31 07 p  m](https://github.com/user-attachments/assets/0ab27d1b-4501-48ea-a5b4-9867daa0dc58)

Pero si los elementos desaparecen del dom, tenemos que usar el componente `<AnimatePresence>` para envolver los componentes que van a desaparecer. 

![image](https://github.com/user-attachments/assets/6b7c5d13-6022-4907-94d1-c86bc3f3a0a6)
![image](https://github.com/user-attachments/assets/a7399f26-843d-4efd-871d-ac12bfc35849)

* En ChallengeItem, vamos a setear la prop de layout y ademas la de exit. Esto para decirle a framer que cuando el componente salga del DOM, ejecute esa animación. 
* En Challenges envolvemos con `<AnimatePresence>` a los elementos que van a participar de la animación. En este caso, tanto la lista (ol) de tareas como el mensaje de fallback `"No challenges found."`. Le seteamos `motion` tanto a `<ol>` como a `<p>` y además les seteamos `key`, para agregar un identificador que le ayude a framer motion a identificarlos separadamente. Siempre debemos agregar una key cuando envolvamos varios elementos en AnimatePresence. Por ultimo, seteamos en ese wrapper el `mode="wait"`. Esto hace que espere a que se cumpla una animación para comenzar la otra, de manera que cuando elminamos el ultimo item de la lista, se ejecuta su animación de exit y luego comienza la del mensaje del fallback, asegurando una transición suave entre los 2 elementos. 

>[!NOTE]
La prop layout anima cambios de posición, por ejemplo cuando cambia la posición de un item en una lista. Pero a veces puede tener complicaciones. En nuestro caso, cuando expandimos la descripción del itema tarea, hay un cambio en el height, lo que produce una animación extraña. Una solución es animar ese div que tiene la descripción del item, para lo cual debemos setearle una animación initial y una exit, y por ello envolverlo en AnimatePresence. Asi le decimos que inicia con un height y opacity en 0, para luego pasar a heigth auto y opacity 1, y luego reestablecer los valores al exit. 

Si queremos reiniciar una animación, podemos simplemente reiniciar el componente con la prop key, que re-monta el componente. 

***

![image](https://github.com/user-attachments/assets/0d6acf0f-433a-4480-923a-0e2679ca45fd)
![image](https://github.com/user-attachments/assets/65f600fb-e0a2-4a88-9585-11af7fb7fef6)

>[!NOTE]
Framer nos facilita obtener valores del scroll para transformarlos y pasarlos a los componentes. Con el useScroll, tenemos los px que el usuario scrolleo y con el useTransform, los convertimos a valores que podamos pasarle a los elementos en los atributos style. scrollY va como 1er argumento, luego un conjunto de valores que va a ser a los que va a atender la funcion, y 3ero el rango de valores hacia donde va a ir. Ejemplo: `const opacityHero = useTransform(scrollY, [0, 300, 500], [1, 1, 0]);`
Acá va a estar atento a los valores de px de scroll de 0, 300 y 500 como breakpoints, y en esos aplicará los valores del siguiente [] , es decir ira desde 1, hacia 1 y luego toda una graduación hasta 0.