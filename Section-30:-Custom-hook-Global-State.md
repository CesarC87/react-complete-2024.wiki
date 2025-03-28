![image](https://github.com/user-attachments/assets/21682be8-f6be-420e-8555-912b47c51686)
![image](https://github.com/user-attachments/assets/dbc498f2-bcd6-4726-9259-3944ae4265b5)
![image](https://github.com/user-attachments/assets/fa347a49-bc82-49da-b9e2-e89e7246672c)

>[!NOTE]
Context API nos sirve para manejar estado global, pero a veces puede no ser lo mas óptimo en temas de performance, sobretodo si hay estados que se actualizan con significativa frecuencia, haciendo que todos los componentes que llaman al Context se renderizen nuevamente. 

>[!NOTE]
En esta sección tenemos un approach donde usamos un custom hook al estilo redux, donde podemos setear si queremos que un componente se "suscriba" o no a la actualización de estado. 
En `index.js` llamamos a `configureStore`, el cual inicializa el store con un objeto actions y un estado. Dentro de `store.js` definimos el custom hook, donde creamos varias cosas. Por un lado, seteamos `globalState`, `listeners` y `actions`, que son objetos/arrays que al ser creado por fuera del custom hook, permanecen globales y pueden ser utilizados por cualquier componente. Dentro de useStore usamos la funcion `setState` de `useState`. Creamos la fx dispatch que toma un identificador de action y un payload, como en useReducer o redux. 
El `newState` será un llamado al metodo de actions que corresponda con ese `actionIdentifier`. Luego se mergea `globalState` con `newState`. 
El hook `useStore` recibe `shouldListen` para saber si tiene que subscribir al componente o no. Si debe, setea en el array de listeners un `setState` y en el bucle for se ejecuta. La fx cleanup `return` del `useEffect` limpia los listeners que no necesita al removerse un componente. 


***
![image](https://github.com/user-attachments/assets/cb3df956-c284-41b5-90e4-376ed6ebd78b)
![image](https://github.com/user-attachments/assets/32811a06-e8b5-48cc-a6e0-a9de4d64ef67)

>[!NOTE]
Dentro del componente products.js renderizamos una lista de ProductItem. Cada vez que el estado se actualiza en Products, se re renderizan todos los componentes ProducItem. Para evitar que esto suceda, seteamos en false la suscripcion dentro de ProducItem, y a su vez lo envolvemos en un react memo. Esto hace que solo se re renderice si las props cambian. En este caso, al clickear en favorito, cambia la prop de isFavorite en solo un componente, y solo ese se rendererizará de nuevo. 

>[!WARNING]
No siempre es conveniente usar react memo:

![image](https://github.com/user-attachments/assets/e2fd5d60-3633-4814-bb5e-820cee75a61f)

