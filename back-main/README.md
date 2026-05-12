# Backend - API REST con Node.js y Express
> Proyecto Innovatech Chile — EP2 DevOps ISY1101

## Descripción
Backend API desarrollado en JavaScript con Node.js y Express. Proporciona endpoints RESTful para gestión de usuarios con conexión a base de datos MySQL.  
Diseñado para ejecutarse dentro de contenedores Docker y desplegarse automáticamente en AWS EC2 mediante un pipeline CI/CD con GitHub Actions.

## Estructura del Proyecto
```
back/
├── .github/
│   └── workflows/
│       └── deploy.yml        # Pipeline CI/CD (build → push → deploy en EC2)
├── server.js                 # Servidor Express principal
├── package.json              # Dependencias Node.js
├── Dockerfile                # Multi-stage build, usuario no root
├── docker-compose.yml        # Stack backend + base de datos MySQL
├── .dockerignore             # Archivos excluidos de la imagen Docker
├── .env.example              # Plantilla de variables de entorno
└── README.md                 # Este archivo
```

## Contenedorización Docker

### Dockerfile — Multi-stage build
El Dockerfile usa **dos etapas** para reducir el tamaño de la imagen final y aplicar mínimo privilegio:

| Etapa | Imagen base | Propósito |
|-------|-------------|-----------|
| `deps` | `node:18-alpine` | Instala solo dependencias de producción |
| `runner` | `node:18-alpine` | Imagen final sin herramientas de build |

**Buenas prácticas aplicadas:**
- Usuario `appuser` sin privilegios root (seguridad)
- Solo dependencias de producción (`npm ci --only=production`)
- Alpine Linux para imagen mínima (~50 MB vs ~300 MB)
- Cache de capas optimizado (COPY package.json antes del código)

### Construir y ejecutar manualmente
```bash
# Construir imagen
docker build -t cristapiad/back-innovatech:latest .

# Ejecutar contenedor
docker run -d \
  --name backend_innovatech \
  --env-file .env \
  -p 3000:3000 \
  cristapiad/back-innovatech:latest
```

### Levantar el stack completo (backend + MySQL)
```bash
# Copiar y editar variables de entorno
cp .env.example .env

# Levantar todos los servicios
docker-compose up -d

# Ver logs
docker-compose logs -f

# Detener
docker-compose down
```

## Persistencia de Datos

Se utiliza un **named volume** (`db_data`) para la base de datos MySQL:

```yaml
volumes:
  db_data:   # Docker gestiona la ubicación en el host
```

**Justificación del named volume sobre bind mount:**
- Docker gestiona el ciclo de vida automáticamente
- Mayor portabilidad entre sistemas operativos
- Mejor rendimiento en Linux
- Persiste aunque el contenedor sea eliminado y recreado

## Variables de Entorno

Copiar `.env.example` como `.env` y ajustar valores:

| Variable | Descripción | Valor Docker |
|----------|-------------|--------------|
| `PORT` | Puerto del servidor | `3000` |
| `DB_HOST` | Host de la base de datos | `db` (nombre del servicio Docker) |
| `DB_USER` | Usuario MySQL | `root` |
| `DB_PASSWORD` | Contraseña MySQL | _(definir)_ |
| `DB_NAME` | Nombre de la base de datos | `proyecto_db` |
| `DB_PORT` | Puerto MySQL | `3306` |

> **Importante:** En Docker usar `DB_HOST=db`. En local usar `DB_HOST=localhost`.

## Pipeline CI/CD — GitHub Actions

### Flujo del pipeline
```
push a rama deploy
        │
        ▼
┌─────────────────┐
│ 1. Checkout     │  Clona el código
├─────────────────┤
│ 2. Login Docker │  Autentica en Docker Hub con secrets
├─────────────────┤
│ 3. Build & Push │  Construye imagen y la publica
│                 │  cristapiad/back-innovatech:latest
├─────────────────┤
│ 4. Deploy EC2   │  SSH a EC2-BACK, detiene contenedor
│                 │  anterior y lanza el nuevo
└─────────────────┘
```

### Trigger
El pipeline se activa **únicamente** con push a la rama `deploy`:
```bash
git push origin deploy
```

### GitHub Secrets requeridos

| Secret | Descripción |
|--------|-------------|
| `DOCKER_USERNAME` | Usuario Docker Hub (`cristapiad`) |
| `DOCKER_TOKEN` | Token de acceso Docker Hub |
| `EC2_BACK_HOST` | IP pública instancia EC2 Backend |
| `EC2_FRONT_HOST` | IP pública instancia EC2 Frontend |
| `EC2_SSH_KEY` | Contenido completo del archivo `.pem` |

### Despliegue manual en EC2 (sin pipeline)
```bash
# En la instancia EC2-BACK
docker pull cristapiad/back-innovatech:latest
docker stop backend_innovatech || true
docker rm backend_innovatech || true
docker run -d \
  --name backend_innovatech \
  --restart unless-stopped \
  --env-file /home/ec2-user/.env \
  -p 3000:3000 \
  cristapiad/back-innovatech:latest
```

## Infraestructura AWS — Arquitectura de Red

### VPC y Subredes
```
VPC: vpc-innovatech (10.0.0.0/16)
│
├── subnet-publica (10.0.1.0/24)  ← Internet Gateway
│   └── EC2-FRONT  IP pública: 34.234.81.179
│         sg-front: puerto 5000 abierto al mundo
│
└── subnet-privada (10.0.2.0/24)  ← Sin acceso desde Internet
    └── EC2-BACK   IP privada: 10.0.2.90
          sg-back: puerto 3000 solo desde sg-front
```

### Security Groups configurados

**sg-front** (EC2-FRONT — subred pública):
| Puerto | Protocolo | Origen | Descripción |
|--------|-----------|--------|-------------|
| 22 | TCP | IP administrador | SSH administración |
| 5000 | TCP | 0.0.0.0/0 | Acceso público Flask |

**sg-back** (EC2-BACK — subred privada):
| Puerto | Protocolo | Origen | Descripción |
|--------|-----------|--------|-------------|
| 22 | TCP | 10.0.1.0/24 | SSH desde bastion (EC2-FRONT) |
| 3000 | TCP | sg-front | API solo desde EC2-FRONT |
| 3306 | TCP | sg-back | MySQL interno |

### Conexión SSH al EC2-BACK (via bastion EC2-FRONT)
El EC2-BACK está en subred privada y no tiene IP pública. Para conectarse se usa EC2-FRONT como bastión:

```bash
# Desde tu Mac, conectar al EC2-BACK saltando por EC2-FRONT
ssh -i devops.pem \
  -o ProxyCommand="ssh -i devops.pem -W %h:%p ec2-user@34.234.81.179" \
  ec2-user@10.0.2.90
```

### Instalación de Docker en EC2-BACK (primera vez)
```bash
sudo yum update -y
sudo yum install -y docker
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
# Cerrar sesión y volver a entrar para aplicar grupo docker
```

### Archivo .env en EC2-BACK
```bash
cat > /home/ec2-user/.env << 'EOF'
PORT=3000
DB_HOST=db_innovatech
DB_USER=root
DB_PASSWORD=Innovatech2026!
DB_NAME=proyecto_db
DB_PORT=3306
EOF
```

## GitHub Secrets configurados

| Secret | Valor |
|--------|-------|
| `DOCKER_USERNAME` | `cristapiad` |
| `DOCKER_TOKEN` | Token de acceso Docker Hub |
| `EC2_FRONT_HOST` | `34.234.81.179` |
| `EC2_BACK_HOST` | `13.223.214.58` (IP elástica referencial) |
| `EC2_BACK_PRIVATE_IP` | `10.0.2.90` (IP privada para deploy) |
| `EC2_SSH_KEY` | Contenido del archivo `devops.pem` |



### Lenguajes y Runtime
- **Node.js**: Versión 18.0.0 o superior
- **npm**: Versión 8.0.0 o superior (incluido con Node.js)

### Dependencias Principales
- **express**: ^4.18.2 - Framework web para Node.js
- **cors**: ^2.8.5 - Middleware para habilitar CORS
- **mysql2**: ^3.6.0 - Driver de MySQL para Node.js
- **dotenv**: ^16.3.1 - Manejo de variables de entorno

### Dependencias de Desarrollo
- **nodemon**: ^3.0.1 - Para desarrollo con recarga automática

## Instalación

```bash
# Instalar dependencias
npm install

# Instalar dependencias de desarrollo
npm install --save-dev nodemon
```

## Configuración

1. Copiar el archivo de variables de entorno:
```bash
cp .env.example .env
```

2. Editar el archivo `.env` con las credenciales de tu base de datos MySQL:
```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_contraseña
DB_NAME=proyecto_db
DB_PORT=3306
```

## Ejecución

```bash
# Para producción
npm start

# Para desarrollo (con recarga automática)
npm run dev
```

## Endpoints de la API

### Usuarios
- `GET /api/usuarios` - Obtener todos los usuarios
- `POST /api/usuarios` - Crear un nuevo usuario
- `PUT /api/usuarios/:id` - Actualizar un usuario existente
- `DELETE /api/usuarios/:id` - Eliminar un usuario

### Ejemplo de uso
```bash
# Obtener todos los usuarios
curl http://localhost:3000/api/usuarios

# Crear un nuevo usuario
curl -X POST http://localhost:3000/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Juan Pérez","email":"juan@example.com","edad":25}'
```

## Puertos Requeridos

### Para funcionamiento en contenedor:
- **Puerto 3000**: Puerto del servidor backend (HTTP)
- **Puerto 3306**: Puerto de conexión a base de datos MySQL (externo)

### Explicación de puertos:
- **3000**: Es el puerto donde escucha el servidor Express para recibir peticiones HTTP
- **3306**: Es el puerto estándar para comunicación con el servidor MySQL

## Estructura del Proyecto
```
backend/
├── server.js          # Archivo principal del servidor
├── package.json       # Configuración de dependencias
├── .env.example       # Ejemplo de variables de entorno
├── .env              # Variables de entorno (crear manualmente)
└── README.md         # Este archivo
```

## Notas Importantes
- Asegúrate de tener MySQL instalado y corriendo antes de iniciar el backend
- La base de datos `proyecto_db` debe existir (ver proyecto `database/`)
- El servidor se reiniciará automáticamente en modo desarrollo si usas `npm run dev`
