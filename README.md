# 🐳 EP2 — Contenedorización y Despliegue en AWS · ISY1101

> **Evaluación Parcial N°2 | Introducción a Herramientas DevOps**  
> Empresa ficticia: **Innovatech Chile** · Dupla: `[Nombre 1]` / `[Nombre 2]`

---

## 📋 Descripción del Proyecto

Este repositorio contiene la configuración completa para **contenedorizar y desplegar** el backend (y/o frontend) de una aplicación web en infraestructura AWS EC2, siguiendo prácticas DevOps reales:

- 🐋 **Docker** con Dockerfiles multi-stage y mínimo privilegio
- 🗄️ **Persistencia de datos** mediante volúmenes Docker (named volumes)
- ⚙️ **Pipeline CI/CD** con GitHub Actions (build → push → deploy)
- ☁️ **Despliegue automático** en instancia EC2 al hacer push en rama `deploy`

---

## 🏗️ Arquitectura del Stack

```
Internet
    │
    ▼
[ EC2 Frontend ] ──────────────► [ EC2 Backend (subred privada) ]
  Puerto 80/443                        Puerto 3000 / 8080
  Contenedor: frontend                 Contenedor: backend
                                       Contenedor: base de datos
                                       Volumen: db_data (named volume)
```

> ⚠️ Solo el Frontend es accesible desde Internet. El Backend reside en subred privada y solo responde peticiones provenientes del Frontend (Security Groups configurados).

---

## 📁 Estructura del Repositorio

```
├── Dockerfile               # Multi-stage build, usuario no-root
├── docker-compose.yml       # Stack completo de servicios
├── .github/
│   └── workflows/
│       └── deploy.yml       # Pipeline CI/CD con GitHub Actions
├── src/                     # Código fuente del servicio
├── .env.example             # Variables de entorno requeridas
└── README.md
```

---

## ⚙️ Requisitos Previos

| Herramienta     | Versión mínima | Uso                          |
|-----------------|---------------|------------------------------|
| Docker Desktop  | 24.x          | Construir y correr contenedores |
| Docker Compose  | 2.x           | Levantar stack multi-servicio |
| AWS CLI         | 2.x           | Interacción con ECR / EC2    |
| Git             | 2.x           | Control de versiones         |
| VS Code         | Cualquiera    | Desarrollo local             |

---

## 🚀 Cómo Levantar el Proyecto Localmente

### 1. Clonar el repositorio

```bash
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
# Editar .env con los valores reales
```

> Ejemplo de variables necesarias en `.env`:
> ```env
> DB_HOST=db
> DB_PORT=5432
> DB_NAME=innovatech_db
> DB_USER=admin
> DB_PASSWORD=supersecret
> APP_PORT=8080
> ```

### 3. Construir y levantar los contenedores

```bash
docker compose up --build
```

### 4. Verificar que los servicios están activos

```bash
docker compose ps
docker compose logs -f
```

> El servicio estará disponible en `http://localhost:<APP_PORT>`

### 5. Detener los contenedores

```bash
docker compose down
# Para eliminar también los volúmenes (¡borra datos!):
docker compose down -v
```

---

## 🐋 Dockerfile — Decisiones Técnicas

El `Dockerfile` utiliza **multi-stage build** para minimizar el tamaño de la imagen final:

```dockerfile
# Etapa 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Etapa 2: Producción (imagen mínima)
FROM node:20-alpine AS production
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
USER appuser          # ← usuario no-root (mínimo privilegio)
EXPOSE 8080
CMD ["node", "src/index.js"]
```

**Beneficios:**
- Imagen final más liviana (sin dependencias de build)
- Ejecución sin permisos root → mayor seguridad
- Capas optimizadas → mejor uso de caché de Docker

---

## 🗄️ Persistencia de Datos

Se utiliza un **named volume** (`db_data`) para la base de datos, definido en `docker-compose.yml`:

```yaml
volumes:
  db_data:
    driver: local
```

**¿Por qué named volume y no bind mount?**

| Tipo          | Ventaja                             | Uso en este proyecto |
|---------------|-------------------------------------|----------------------|
| Named Volume  | Gestionado por Docker, portable     | ✅ Base de datos      |
| Bind Mount    | Sincronización directa con host     | Solo desarrollo local |

Los named volumes aseguran que los datos de la base de datos **persisten entre reinicios** del contenedor sin depender de la ruta del sistema de archivos del host.

---

## 🔄 Pipeline CI/CD — GitHub Actions

El pipeline se activa automáticamente con cada **push a la rama `deploy`**:

```
push → rama deploy
        │
        ▼
   [1. Build] → docker build -t <imagen>
        │
        ▼
   [2. Push]  → Publica en ECR / Docker Hub
        │
        ▼
   [3. Deploy] → SSH a EC2 → docker pull → docker compose up -d
```

### Secrets requeridos en GitHub

Configurar en `Settings → Secrets and variables → Actions`:

| Secret              | Descripción                          |
|---------------------|--------------------------------------|
| `AWS_ACCESS_KEY_ID` | Credencial IAM para ECR              |
| `AWS_SECRET_ACCESS_KEY` | Clave secreta IAM               |
| `AWS_REGION`        | Región de AWS (ej: `us-east-1`)      |
| `EC2_HOST`          | IP pública o dominio de la instancia |
| `EC2_SSH_KEY`       | Clave privada SSH para acceder a EC2 |
| `ECR_REPOSITORY`    | URI del repositorio en ECR           |

### Snippet del workflow (`.github/workflows/deploy.yml`)

```yaml
on:
  push:
    branches: [deploy]

jobs:
  build-push-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and Push Docker image
        run: |
          docker build -t ${{ secrets.ECR_REPOSITORY }}:latest .
          docker push ${{ secrets.ECR_REPOSITORY }}:latest

      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ec2-user
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            docker pull ${{ secrets.ECR_REPOSITORY }}:latest
            docker compose -f /home/ec2-user/app/docker-compose.yml up -d
```

---

## ☁️ Despliegue en AWS EC2

### Pasos para despliegue manual inicial

```bash
# 1. Conectarse a la instancia EC2
ssh -i <key.pem> ec2-user@<IP_PUBLICA_EC2>

# 2. Instalar Docker y Compose en EC2
sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo usermod -aG docker ec2-user

# 3. Clonar el repositorio
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>

# 4. Configurar variables de entorno
cp .env.example .env && nano .env

# 5. Levantar el stack
docker compose up -d
```

> Tras el setup inicial, todos los despliegues posteriores son **automáticos** mediante el pipeline CI/CD.

---

## 🔒 Seguridad — Security Groups AWS

| Instancia   | Puerto | Origen         | Motivo                     |
|-------------|--------|----------------|----------------------------|
| Frontend    | 80/443 | 0.0.0.0/0      | Acceso público HTTP/HTTPS  |
| Frontend    | 22     | IP del equipo  | SSH administración         |
| Backend     | 8080   | SG Frontend    | Solo tráfico interno       |
| Backend     | 22     | IP del equipo  | SSH administración         |

---

## 📝 Historial de Commits

Los commits siguen el formato **Conventional Commits**:

```
feat: agrega Dockerfile multi-stage para backend
fix: corrige variables de entorno en docker-compose
docs: actualiza README con instrucciones de despliegue
ci: configura pipeline CI/CD con GitHub Actions
chore: agrega .env.example con variables requeridas
```

---

## 👥 Autores

| Nombre         | GitHub           |
|----------------|------------------|
| [Nombre 1]     | [@usuario1](https://github.com/usuario1) |
| [Nombre 2]     | [@usuario2](https://github.com/usuario2) |

---

> **Asignatura:** ISY1101 — Introducción a Herramientas DevOps  
> **Institución:** DUOC UC · 2025
