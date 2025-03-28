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