>[!NOTE]  
![image](https://github.com/user-attachments/assets/3228be68-06ca-4864-b955-110b83883482)

El router nos permite tener una funcion loader para hacer requests antes de entrar al componente. 
Para acceder a la data desde un componente, debemos importar el hook `useLoaderData` y extraerla desde ahi

![image](https://github.com/user-attachments/assets/27f0c0e0-3f12-4fa5-bd02-cbdc9c6e3147)
![image](https://github.com/user-attachments/assets/a49e1d44-f373-4de8-b782-fc94943730ba)

>[!NOTE]
El loader se ejecuta en el momento en que la ruta entra en juego, por lo que desplegará la ruta y sus componentes una vez que la data vino bien del server. 

>[!TIP]
También podemos agregarle un componente de error. Si ocurre un error, react router se encarga de capturarlo y desplegar el componente de error que le mandemos
![image](https://github.com/user-attachments/assets/fb57173e-5947-41d9-bc82-0733ef6cd7fe)

>[!TIP]
Podemos también crear nuestro propio ErrorBoundary

import React, { Component } from 'react';

export class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error);
    console.error('Component stack:', errorInfo.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="min-h-screen bg-gray-50 flex items-center justify-center p-4">
          <div className="max-w-md w-full bg-white rounded-lg shadow-lg p-6">
            <div className="mb-4">
              <h2 className="text-xl font-semibold text-gray-800">⚠️ Something went wrong</h2>
            </div>
            <p className="text-gray-600 mb-4">
              We apologize for the inconvenience. Please try refreshing the page or contact support if the problem persists.
            </p>
            <button
              onClick={() => window.location.reload()}
              className="w-full bg-indigo-600 text-white py-2 px-4 rounded-lg hover:bg-indigo-700 transition-colors"
            >
              Refresh Page
            </button>
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}