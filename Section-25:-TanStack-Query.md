![image](https://github.com/user-attachments/assets/ebea7735-a94b-42d9-ba4f-bcbbe73c642e)
>[!NOTE]
Tanstack / react query realiza requests con la ventaja de hacer un refetch cada vez que se sale de la pestaña y se vuelve, lo que permite tener info actualizada en todo momento, y a su vez "cachea" la data, por lo que si no hay cambios disponibiliza la data inmediatamente, mejorando la performance de la app. Cada componente que use la misma queryKey tendrá el mismo comportamiento, por lo que no habria que hacer refetchs innecesarios, y por detras se fija si hay algo nuevo. 

![image](https://github.com/user-attachments/assets/ae98591e-7a57-41b8-83cb-5a6cd387c5db)
>[!NOTE]
Con `staletime` seteamos el tiempo de espera hasta hacer otro refetch. Por default es 0. Con `gcTime` seteamos el tiempo maximo de guardado de info en cache

![image](https://github.com/user-attachments/assets/24ac0cb7-2e3b-4a9c-885f-b1d09cbddad0)
![image](https://github.com/user-attachments/assets/ea37b1a3-0ee5-4031-99cc-c524a8d62cd2)

>[!NOTE]
Al setear una key dinámica, tenemos una manera de hacer request siempre que cambie el estado o input, y teniendo la data cacheada. 
El enabled sirve para que solo haga el fetch cuando se cumpla la condicion

>[!TIP]
Diferencia entre isLoading e isPending:
`isLoading` will be true only on the initial load when there's no data.
`isPending` will be true on the initial load and also during background refetches.
If you have `staleTime` set, a query might refetch in the background without triggering `isLoading`, but it will still trigger `isPending`.

![image](https://github.com/user-attachments/assets/473b7033-44da-4d62-ae80-97a1f2e98b25)
![image](https://github.com/user-attachments/assets/df585a84-5c7d-4a17-b79b-4cb20f2ea476)
>[!NOTE]
Si queremos hacer un POST, podemos hacerlo con useQuery, pero useMutation esta optimizado para POST requests, ya que solo accede cuando se lo pedimos y no cuando se monta el componente.

![image](https://github.com/user-attachments/assets/0ac3107a-6977-4287-8446-f5922ea817e0)
>[!TIP]
Cuando hacemos un POST, el metodo onSuccess nos permite realizar una acción cuando el request es exitoso. De esa manera podemos, por ejemplo, renavegar hacia cierta ruta.
También, el método invalidateQueries "invalida" las keys definidas ahi, lo que hace que se vuelva a hacer un refecth. Eso es para que al postear la data, a su vez el componente que hizo el GET, vuelva a hacer el fetch y tenga la data actualizada. 

<img width="318" alt="image" src="https://github.com/user-attachments/assets/67dfdff1-dfd7-451b-b174-e9deb43e2fc1" />

>[!NOTE]
Con refetchType, podemos decirle que no haga un refetch automatico, y solo lo haga cuando se le pida

<img width="607" alt="image" src="https://github.com/user-attachments/assets/b1bf1ef5-0d4f-47f3-9a07-0dd6b86cf54e" />

>[!NOTE]
`useMutation` nos ofrece métodos para actualizar el estado de manera inmediata y no tener que esperar a que el request sea exitoso o no. Esto se conoce como "**optimistic updating**", que seria analogo a hacer un update del state y luego verificar si el request falló o no. Usamos esto como una promesa de que el estado se va a actualizar correctamente, y sino, hacemos un "rollback". 
`onMutate` tiene como argumento (data) que justamente es la data que estamos pasando por el request (POST, etc). El método cancelQueries "limpia el estado" para que no se mezclen los updates. Primero hacemos eso, y luego obtenemos la data que teniamos hasta ahora, sin lo nuevo que estamos enviando. Eso es para tener una copia o "snapshot" del estado hasta el momento, sin el nuevo request. Luego tenemos que setear una actualización de estado con lo nuevo, para que la UI se actualice de manera inmediata. Retornamos { previousEvent }, que es la data anterior o "snapshot", que será luego nuestro contexto. 
Con el método `onError`, si tenemos una falla en el request, volvemos a poner la data que teniamos antes, el snapshot, y eso funciona como un "rollback" del update. 
Finalmente, el `onSettled` funciona como un "finally" de las promesas, es decir, se ejecutara al final del request, independientemente de si fue un 200 o 400. Este invalidateQueries lo realizamos para que, por mas que hayamos hecho el optimistic updating, hagamos un refetch de la info por detras para asegurarnos de tener la info actualizada.