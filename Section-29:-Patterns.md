## Compund component pattern

![image](https://github.com/user-attachments/assets/e78e8649-1ea6-4459-8769-b72282b32afd)
![image](https://github.com/user-attachments/assets/ba2e3a1d-6d70-48ab-97ce-2a5c82751029)

>[!NOTE]
El patrón compund component trata de utilizar componentes que estan acoplados a otros, mas especificamente, sus containers. Por ejemplo, los elementos <select> y <option> de HTML, van juntos. En este caso, tenemos Accordion y Accordion item, al igual que content. Desde accordion hacemos que sea un componente wrapper con la prop `children`, y usamos un context para pasar info relacionada entre esos componentes. 


## Render props pattern
![image](https://github.com/user-attachments/assets/ace67762-4293-4535-a70d-ce76a8f93fbf)
![image](https://github.com/user-attachments/assets/2d3d3d3d-38e0-4639-b01f-76c5cb3f4346)


Este patron busca que children sea una funcion que devuelva algo renderizable. Esto nos puede venir bien cuando tenemos un componente que debe devolver algo y se adapta segun lo que le pasemos. En este caso, tenemos un componente de busqueda basico, que si le pasamos un array de items donde tenemos objetos con imagenes, etc, entonces podemos pasarle como children una funcion que devuelve un `Place.jsx`, wrapeando el contenido y mostrandolo de mejor manera. Por otro lado, si tenemos un array mas basico de strings, le pasamos tambien una funcion pero que solo devuelva el item, y será mostrado igual. 

>[!NOTE]
Una manera apropiada de usar debouncing, es almacenar un timeOut dentro de un ref. Cada vez que el usuario ingresa un input, la funcion handler chequea si hay un timer existente, y si lo hay, lo limpia, y pasa a hacer uno nuevo. De esa manera solo en el ultimo key input, se realiza un unico setTimeOut para setear el estado. Por ultimo, ese timeOut debe resetear el current, para que al volver a tipear y ejecutar la funcion, el primer if no quede activo. 