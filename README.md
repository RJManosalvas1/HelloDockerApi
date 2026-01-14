# 🐳 Microservicio con Docker y Serverless (Azure Functions)

Este proyecto demuestra la implementación de una **API REST sencilla** utilizando dos enfoques modernos de arquitectura:

1. **Microservicio contenedorizado con Docker**
2. **Arquitectura Serverless usando Azure Functions**

El objetivo es comparar ambas tecnologías en términos de facilidad de implementación, complejidad y escalabilidad.

---

## 📌 Funcionalidad

Ambas implementaciones exponen el siguiente endpoint HTTP:

GET /hello?name=Ana

bash

### Respuesta esperada
```json
{
  "message": "Hola Ana desde Docker"
}
```
(En la versión Serverless la respuesta es: "Hola Ana desde Serverless")

🧱 Parte 1: Microservicio con Docker
🔹 Tecnologías utilizadas
Node.js

Express

Docker

Docker Hub

📂 Estructura del proyecto
```
hello-docker-api/
├── index.js
├── package.json
├── package-lock.json
├── Dockerfile
└── .dockerignore
```
▶️ Ejecución local
Construcción de la imagen Docker
bash
```
docker build -t hello-docker-api .
```
Ejecución del contenedor
bash
```
docker run -p 3000:3000 hello-docker-api
```
Prueba en el navegador
```
http://localhost:3000/hello?name=Ana
```
📸 Evidencias

Construcción de la imagen Docker

Contenedor ejecutándose

Respuesta del endpoint en el navegador

<img width="1919" height="1028" alt="Docker funcionando" src="https://github.com/user-attachments/assets/4b38d6ae-1ccb-42ca-ae0c-1ceb15e56b99" />
<img width="1527" height="712" alt="image" src="https://github.com/user-attachments/assets/e9c5d99a-be82-40cb-a9f5-3b593101d1b6" />

☁️ Publicación en Docker Hub
La imagen fue subida correctamente a Docker Hub para su reutilización y despliegue remoto.

📸 Agregar aquí captura de Docker Hub con la imagen publicada.

⚡ Parte 2: Serverless con Azure Functions
🔹 Tecnologías utilizadas
Azure Functions

Azure Functions Core Tools

Node.js

HTTP Trigger

📂 Estructura del proyecto
```
hello-azure-func/
├── src/
│   └── functions/
│       └── hello.js
├── package.json
├── host.json
└── local.settings.json
```
▶️ Ejecución local
Verificación de Azure Functions
bash
```
func --version
```
Inicio de la función

bash
```
func start
```
Endpoint generado

```
http://localhost:7071/api/hello?name=Ana
```
📸 Evidencias

Versión de Azure Functions Core Tools

Ejecución de ```func start```

Respuesta del endpoint en el navegador

<img width="1918" height="1031" alt="Azure Functions funcionando" src="https://github.com/user-attachments/assets/8133979d-6d32-4bd2-8979-c69516e60dc8" />
📊 Comparación de Tecnologías
¿Qué fue más rápido de implementar y desplegar?
El microservicio con Docker fue más rápido de implementar localmente.

Serverless es más rápido de desplegar y escalar en producción al no requerir gestión de servidores.

¿Qué complejidad encontré en cada tecnología?
Docker

Creación y optimización del Dockerfile.

Gestión de puertos y dependencias.

Publicación de imágenes en Docker Hub.

Serverless (Azure Functions)

Configuración del runtime y modelo de programación.

Dependencia del tooling (Core Tools).

Curva inicial para entender triggers y estructura.

¿Qué arquitectura se recomienda para picos de alto tráfico?
Serverless es ideal para picos impredecibles por su escalabilidad automática.

Docker con orquestación es mejor para cargas estables y servicios de larga duración.

Un enfoque híbrido combina lo mejor de ambos mundos.

✅ Conclusión
Este proyecto permitió comparar dos arquitecturas ampliamente utilizadas en la industria.
Mientras Docker ofrece mayor control sobre el entorno, Serverless destaca por su simplicidad operativa y escalabilidad automática, siendo ambas tecnologías complementarias según el contexto del sistema.

👨‍💻 Autor
Nombre: Roberto Manosalvas

Asignatura: Arquitectura de Software

Fecha: 14/01/2026

---








