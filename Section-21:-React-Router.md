>[!NOTE]  
![image](https://github.com/user-attachments/assets/3228be68-06ca-4864-b955-110b83883482)

El router nos permite tener una funcion loader para hacer requests antes de entrar al componente. 
Para acceder a la data desde un componente, debemos importar el hook `useLoaderData` y extraerla desde ahi

![image](https://github.com/user-attachments/assets/27f0c0e0-3f12-4fa5-bd02-cbdc9c6e3147)
![image](https://github.com/user-attachments/assets/a49e1d44-f373-4de8-b782-fc94943730ba)

>[!TIP]
Es una alternativa a hacer un fetch dentro de cada componente con un useEffect

>[!NOTE]
El loader se ejecuta en el momento en que la ruta entra en juego, por lo que desplegará la ruta y sus componentes una vez que la data vino bien del server. 

>[!TIP]
También podemos agregarle un componente de error. Si ocurre un error, react router se encarga de capturarlo y desplegar el componente de error que le mandemos
![image](https://github.com/user-attachments/assets/fb57173e-5947-41d9-bc82-0733ef6cd7fe)

>[!TIP]
Podemos también crear nuestro propio ErrorBoundary
![image](https://github.com/user-attachments/assets/40437847-d348-448c-a3d5-37f9b0bdea65)

>[!NOTE]
Usamos una clase y no un componente funcional ya que la clase permite capturar los errores antes que se renderice el componente. Para eso tenemos el método estático `getDerivedStateFromError`, al igual que `componentDidCatch`. 

>[!NOTE]
ErrorPage:
![image](https://github.com/user-attachments/assets/912dc6d3-7391-469c-9cd6-694ecd702b40)

>[!NOTE]
Loader:
![image](https://github.com/user-attachments/assets/f257935c-62b3-40a8-9897-b00ebbe3b20b)

>[!NOTE]
El hook useLoaderData busca siempre el loader en el mas alto nivel, por lo que puede llevar a romper la app si el loader lo tenemos declarado en la base. Para eso, ponemos un "id" en las rutas, y con ese accedemos en el componente, con el hook useRouteLoaderData
![image](https://github.com/user-attachments/assets/c37a3fbd-c63a-47ee-a952-f8f7c03f17c8)

>[!NOTE]
React-router nos ayuda también a manejar formularios. En vez de usar una funcion handler para manerjar los submits, podemos hacer:
![image](https://github.com/user-attachments/assets/e6d87d3e-4b1b-46c8-aec8-70e051aac180)
![image](https://github.com/user-attachments/assets/beab3fa3-b302-4aa2-87be-b273436afb36)
![image](https://github.com/user-attachments/assets/7cd2936d-5242-4771-8823-05bc6d7557a4)
![image](https://github.com/user-attachments/assets/67a8cb8c-6073-439d-969a-6c551a7b463e)

>[!WARNING]
Si tenemos un Form en una ruta y también como parte de un layout, ejemplo, si esta en el navigation, cada vez que activemos el form, deberiamos tener un action en cada ruta. Para evitar duplicar codigo, podemos usar el hook useFecther. Nos sirve para trigerear una accion sin dirigirnos hacia la ruta donde pertenece la accion. Con la prop action le indicamos la ruta donde busca el action

![image](https://github.com/user-attachments/assets/16342453-a091-4cfa-aee4-289dc7802309)

>[!NOTE]
Una manera de saber si hay data cargandose cuando entramos en las rutas, es a través del useNavigation
![image](https://github.com/user-attachments/assets/aed34844-14a0-4cf2-b80f-3833054ec055)
Otra manera es usando la funcion `defer` para mostrar partes del componente aunque todavía no este lista la data. 

>[!NOTE]
![image](https://github.com/user-attachments/assets/6065b4df-4234-438a-a520-aa9f6b8c957e)
Para proteger las rutas, usamos funciones loader que chequeen, por ejemplo, si el usuario está autenticado. 
![image](https://github.com/user-attachments/assets/8759b457-41c1-498b-beb3-9c52195188cb)



