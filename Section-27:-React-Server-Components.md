React Server Components

<img width="871" alt="image" src="https://github.com/user-attachments/assets/b498df73-6841-410b-88b5-e50dcf1edaf5" />


Ventajas: 

- Cuando renderizamos un componente del lado del servidor, menos codigo tenemos que enviar al cliente, porque ya lo renderizamos previamente.
- Podemos hacer fetch de data del lado del servidor, sin necesidad de exponerlo del lado del cliente. 

<img width="1023" alt="image" src="https://github.com/user-attachments/assets/ebd3b775-7d89-455b-b682-4f27255cdf13" />

>[!NOTE]
Podemos renderizar un client component dentro de un server component, pero no podriamos hacer lo contrario. La alternativa es si el client component envuelve con children al server component. 

<img width="525" alt="image" src="https://github.com/user-attachments/assets/a12f5c44-671c-406b-9930-a9ce3193b56e" />

>[!NOTE]
Los server components simplifican mucho el data fetching, ya que este código nunca se ejecuta del lado del cliente, por lo que no tendriamos que hacer un useEffect y esperar a llamar a la api, sino que directamente hacemos la peticion y la servimos desde el back. Tambien podemos hacer un fetch con node, cosa que no podriamos con un client component. 

<img width="570" alt="image" src="https://github.com/user-attachments/assets/70310945-d9e4-4510-a885-2efedc9cb304" />

>[!NOTE]
Podemos ejecutar server actions como código que se ejecuta del lado del server. Para esto tenemos la directiva 'use server'. 

<img width="605" alt="image" src="https://github.com/user-attachments/assets/af65fc9d-0ce4-409b-88b0-8edeb53b8fae" />
<img width="594" alt="image" src="https://github.com/user-attachments/assets/de9f525c-99ac-4d2a-9dfa-736a78a1c9b2" />

>[!NOTE]
Tambien podriamos llevar la funcion a otro archivo (lib/actions.js por ej), donde podemos declarar `'use server'` en todo ese archivo y exportar la funcion que deseamos. Esto es util si tenemos que usar una funcion con esa directiva pero dentro de un `'use client'` component, ya que no es posible definir una funcion con use server dentro de un client component, pero si podemos importarla desde otro archivo con esa directiva. 

### use() Hook

<img width="476" alt="image" src="https://github.com/user-attachments/assets/51001afe-afd8-4981-87e6-6f403868bb1f" />
<img width="460" alt="image" src="https://github.com/user-attachments/assets/1be8f3f0-6dda-4fa6-8ac6-1358a5523330" />

<img width="613" alt="image" src="https://github.com/user-attachments/assets/0cdb386b-4c7f-4f91-b0bc-126d2503136f" />

>[!NOTE]
El hook `use()` se usa para manejar recursos. Cuando le pasamos una promesa, podemos hacer que ese componente se suspenda hasta que la promesa se resuelva. Para eso neceistamos envolverlo en `<Suspense/>`. Esto nos ahorra todo el boilerplate tradicional de manejar estados de `data`, `loading` y `error` con el `useEffect`. Es especialmente poderoso cuando se combina con React Server Components y Suspense, formando parte de la nueva estrategia de React para el manejo de datos.
En este caso, mandamos una promesa como prop a `<UsePromiseDemo/>` y la usamos con el use() dentro del mismo, de manera que una vez que se resuelva, vamos a tener habilitado el componente. Por eso es necesario envolverlo en suspense y un errorBoundary para manejar los posibles errores de la promesa, a la vez que el pending de la misma. 
