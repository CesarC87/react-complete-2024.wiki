![image](https://github.com/user-attachments/assets/430da230-82de-4492-885b-d341fd323be0)

>[!NOTE]
NextJs es una libreria-framework que contiene funciones utiles al momento de desarrollar apps en react. Next nos permite renderizar los componentes del lado del servidor, lo cual nos permite tener el DOM precargado desde el server, mejorando, por ejemplo, el SEO. 
Next reserva palabras como page y layout. Page nos permite declarar una página, que Next tomará como tal y dispondrá de elementos propios como el path (usePath) y otras características. Layout permite, justamente, tener un layout que envuelve un children, y nos permite desplegar elementos para toda la app

<img width="372" alt="image" src="https://github.com/user-attachments/assets/71f86f7d-6fe2-49cc-b006-4c232bf3050d" />

<img width="693" alt="image" src="https://github.com/user-attachments/assets/3beb7943-8f98-42c3-9fe1-d4f7c4332c0b" />

Otra utilidad de Nextjs es la posibilidad de hacer un componente async. De esta manera podemos hacer un await de aquello que querramos esperar como data (similar al useLoader de react-router). Mientras cargamos la data, podemos usar otro de los archivos reservados, loading.js, donde ponemos un componente de espera (texto, spinner, etc.), que será el que Next mostrará cuando haya que esperar a la información solicitada. NextJs renderiza los componentes del lado del servidor, a menos que indiquemos que se rendericen del lado del cliente. Esto ultimo es necesario cuando tenemos que usar los hooks de react, para lo cual indicamos al principio del archivo un `'use client'` o `'use server'` segun necesitemos. El use server nos permite declarar que las funciones se ejecuten del lado del servidor, lo que es una ventaja para hacer las peticiones directo del backend, evitando cuestiones de seguridad. 

![image](https://github.com/user-attachments/assets/8a569a2f-e818-439b-97f6-83261ab01a22)


![image](https://github.com/user-attachments/assets/08d7f961-07aa-4c99-ab53-97c988809eae)

>[!NOTE]
Otra manera, mas optima, de manera los estados de espera, es la de hacer un componente aparte que llame a la data, siendo un componente async, y envolverlo en un Suspense de react. Esto hace que podamos mandarle como fallback un componente de espera, y mostrar ese "spinner" o lo que fuera en ciertas secciones de nuestra app, en vez de en toda la home. 

![image](https://github.com/user-attachments/assets/9440af80-5c39-4fc0-9767-6299a2bcd92e)
![image](https://github.com/user-attachments/assets/346bc402-a360-4d3f-a2e6-d33617cfdfee)

>[!NOTE]
Los slugs son una manera dinamica de obtener rutas anidadas. En este caso tenemos una ruta `/meals` y el usuario puede ir a la ruta `/meals/carbonara`. Nextjs dispondrá una `page` y recibira los parametros de la ruta. Esos Params pueden accederse a traves de props especiales que manda Next, como `{ params }`, y a partir de ahi se puede saber el parametro que ingreso el usuario, usandolo para hacer el get especifico de ese item. 

<img width="323" alt="image" src="https://github.com/user-attachments/assets/8e8bfa26-9586-4a80-981d-d6706cc392db" />

>[!TIP]
Si tenemos un error de request, 4XX, podemos usar la funcion `notFound()` propia de nextjs, que busca el mas próximo not-found.js para ejecutar, en vez de usar el componente de error generico, para diferenciar mejor los errores. 

<img width="678" alt="image" src="https://github.com/user-attachments/assets/8093899a-6e2b-487a-8d00-6f1097a1257a" />

>[!NOTE]
Usualmente manejamos forms mediante el onSubmit, donde ponemos una funcion que recolecte toda la data de los inputs y luego la envia al backend a traves de un request. 
Con Nextjs tenemos una manera de hacer una funcion que se ejecute el server

<img width="358" alt="image" src="https://github.com/user-attachments/assets/f420e3e1-5721-42bf-8024-53879ecb5650" />

>[!TIP]
El handler tiene formData como argumento incluido, del cual podemos sacar la info del form.

<img width="588" alt="image" src="https://github.com/user-attachments/assets/f81715d0-78e4-4118-abd0-ee389a839854" />

>[!NOTE]
Otra forma de manejar formularios es con el hook useActionState. Este hook disponibiliza la data del formulario, el estado de upload y el setState para manejar el submit. Debemos pasarle una funcion, que será la encargada de manejar la info del form y hacer el request a la BBDD, así como un estado inicial. La funcion handler deberá contener 2 argumentos: prevState ( el estado previo) y formData, que tendra toda la info del form

<img width="423" alt="image" src="https://github.com/user-attachments/assets/35634dc5-538e-4959-97b0-af1816bbc8c2" />

>[!TIP]
Cuando usamos la funcion handler del submit, podemos hacer tambien un revalidatePath. Esto es util ya que nextjs cachea las paginas en produccion, por lo que si hacemos un submit y redirigimos hacia /meals , no se actualizará la información porque queda con la cacheada. Con este metodo le decimos que haga un refetch.

