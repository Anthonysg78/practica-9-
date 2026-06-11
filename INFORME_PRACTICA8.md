# INSTITUTO SUPERIOR TECNOLÓGICO SUDAMERICANO
## CARRERA DE DESARROLLO DE SOFTWARE

**Asignatura:** TENDENCIAS TECNOLÓGICAS - [10833]  
**Estudiante:** Anthony Sagbay  
**Semana:** 8  
**Fecha:** 10 de junio de 2026  
**Actividad:** PRÁCTICA 8 - Contenerización de una aplicación frontend React y backend Node.js

---

# 1. Título

Contenerización de aplicación frontend React y backend Node.js (NeuroRobotics IoT) mediante Docker Compose con proxy inverso Nginx.

---

# 2. Tiempo de duración

60 minutos.

---

# 3. Fundamentos

Docker simplifica el empaquetado de aplicaciones web modernas distribuidas en microservicios o capas. En esta práctica se implementó un sistema de control clínico y telemetría en tiempo real para el proyecto de titulación/Piensa del área de **NeuroRobotics**:

- **React Frontend:** Interfaz de usuario interactiva y estilizada (Dark Mode con diseño premium y telemetría simulada en tiempo real) compilada y servida mediante Nginx.
- **Node.js/Express Backend:** API REST que gestiona expedientes médicos (`Patients`) e historiales clínicos (`ClinicalSession`) para simulaciones biométricas de IoT.
- **Nginx como Proxy Inverso:** Servidor web en el contenedor frontend configurado para interceptar llamadas a `/api/*` y redirigirlas internamente al backend a través de la red privada virtual de Docker. Esto resuelve los problemas de origen cruzado (CORS) y el direccionamiento local de nombres de host.
- **Networking de Docker:** Red bridge personalizada (`red-practica8`) que aísla los servicios y permite una resolución DNS interna mediante los nombres de servicio declarados.
- **Build Multi-etapa (Multi-stage Build):** Optimización del Dockerfile del frontend para compilar los recursos estáticos de React con Node.js y, en una segunda fase, mover únicamente el empaquetado final a un contenedor ligero de Nginx, reduciendo drásticamente el peso de la imagen resultante.

---

# 4. Conocimientos previos

- Configuración y estructuración de proyectos React y servidores Node.js/Express.
- Uso del comando `docker-compose` para la orquestación multicapa de servicios.
- Conceptos fundamentales de enrutamiento proxy inverso con Nginx.

---

# 5. Objetivos

- Construir contenedores independientes para los componentes frontend y backend de una aplicación web real.
- Configurar un proxy inverso Nginx que unifique los endpoints de API y el serving de archivos estáticos bajo un solo puerto externo.
- Establecer una red interna segura para la comunicación directa entre contenedores.
- Validar el despliegue del Portal Clínico NeuroRobotics y el simulador de telemetría IoT mediante navegación web y capturas de pantalla de auditoría.

---

# 6. Equipo necesario

- Computador con sistema operativo Windows 10/11.
- Docker Desktop con soporte WSL 2 habilitado.
- Editor de código y consola de comandos PowerShell/CMD.
- Navegador web moderno.

---

# 7. Procedimiento

## Paso 1: Configuración de la Red y Composición de Servicios (Docker Compose)

Se orquestó el entorno multi-contenedor mediante la declaración del archivo `docker-compose.yml` en la raíz del proyecto.

```yaml
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: backend-estudiantes
    ports:
      - "3001:3001"
    networks:
      - red-practica8
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:3001/api/health', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: frontend-estudiantes
    ports:
      - "3000:80"
    networks:
      - red-practica8
    depends_on:
      - backend
    restart: unless-stopped

networks:
  red-practica8:
    driver: bridge
```

### Evidencia
![Estructura de Orquestación](image.png)

## Paso 2: Creación de la API Backend en Node.js

Se implementó el backend en `backend/index.js` exponiendo las entidades `patients` y `sessions` de NeuroRobotics en el puerto `3001`.

```javascript
const express = require("express");
const cors = require("cors");

const app = express();
const PORT = 3001;

app.use(cors());
app.use(express.json());

// Endpoints REST
app.get("/api/health", (req, res) => { ... });
app.get("/api/patients", (req, res) => { ... });
app.post("/api/patients", (req, res) => { ... });
app.put("/api/patients/:id/status", (req, res) => { ... });
app.get("/api/sessions", (req, res) => { ... });
app.post("/api/sessions", (req, res) => { ... });

app.listen(PORT, "0.0.0.0", () => {
  console.log(`✅ API de NeuroRobotics corriendo en http://0.0.0.0:${PORT}`);
});
```

### Evidencia del Dockerfile del Backend
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3001
CMD ["node", "index.js"]
```

## Paso 3: Configuración del Proxy Inverso Nginx en el Frontend

Se configuró `frontend/nginx.conf` para resolver la comunicación browser → backend de manera interna mediante proxy inverso en el puerto 80 del contenedor.

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location /api/ {
        proxy_pass         http://backend:3001;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Evidencia del Dockerfile Multi-etapa del Frontend
```dockerfile
# Etapa 1: Construcción
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Etapa 2: Servido
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Paso 4: Construcción y Despliegue de los Contenedores

Se ejecutó la compilación y levantamiento de la infraestructura utilizando Docker Compose CLI.

```bash
docker-compose down
docker-compose up --build -d
```

### Evidencia
![Lanzamiento de Docker Compose](image-5.png)

## Paso 5: Verificación de Estado (Docker PS)

Se confirmó la correcta ejecución de los contenedores frontend y backend y su integración en red.

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### Evidencia
![Docker PS Terminal](image-6.png)

## Paso 6: Verificación de la Aplicación en el Navegador (Telemetría IoT)

Se ingresó a `http://localhost:3000/`, se registró un paciente de prueba, se inició una sesión de consulta terapéutica y se validó la recepción en tiempo real de métricas IoT biométricas del peluche terapéutico.

### Evidencia de la Simulación Telemetría IoT
![Simulación Activa](image-7.png)

---

# 8. Diagrama de Arquitectura de la Solución

```mermaid
graph TD
    subgraph "Navegador Cliente (Host Windows)"
        P3000[Puerto 3000] -->|Acceso HTTP| FE
    end

    subgraph "Red Virtual Docker: red-practica8"
        FE[Contenedor: React Frontend + Nginx]
        BE[Contenedor: Node.js Backend]
        
        FE -->|Proxy /api/*| BE
    end
```

---

# 9. Resultados y Conclusiones

Se logró contenerizar de manera exitosa una aplicación de arquitectura dividida (Frontend React y Backend Node.js Express).

El uso de un proxy inverso Nginx dentro del contenedor frontend permitió unificar las peticiones bajo el puerto 3000 sin exponer de forma externa el backend, evitando problemas de CORS en el navegador.

La simulación e integración de telemetría IoT (fuerza de abrazo, pulsaciones por minuto y giroscopio) adaptada al proyecto real de NeuroRobotics (Piensa) por el estudiante Anthony Sagbay demuestra la escalabilidad de Docker para encapsular sistemas ciberfísicos distribuidos y herramientas de monitoreo en salud infantil.

---

# 10. Referencias (APA 7)

Docker Inc. (2026). *Docker Documentation: Multi-stage builds*. https://docs.docker.com/build/building/multi-stage/

Nginx Inc. (2026). *NGINX Reverse Proxy Reference Guide*. https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

React.org. (2026). *Getting Started with React and Docker*. https://react.dev/

Expressjs.com. (2026). *Express routing and CORS middleware*. https://expressjs.com/
