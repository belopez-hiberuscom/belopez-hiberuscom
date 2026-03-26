# 🚀 Backend Modular Template

![Node.js](https://img.shields.io/badge/node-%3E%3D16.0.0-green)
![License](https://img.shields.io/badge/license-MIT-blue)

Template backend modular, multi-entorno y multi-tenant, desarrollado con NestJS, TypeORM y microservicios (RabbitMQ listo para usar). Ideal para cualquier tipo de sistema backend escalable.

## 📚 Tabla de Contenidos

- [🚀 Instalación](#installation)
- [🏃 Ejecución](#running-the-app)
- [📁 Estructura del Proyecto](#estructura-del-proyecto)
- [🛡️ Seguridad](#seguridad)
- [🗄️ Microservicios y RabbitMQ](#microservicios-y-rabbitmq)
- [📄 Licencia](#license)

## 🗄️ Microservicios y RabbitMQ

- Configuración lista para usar con RabbitMQ (ver `.env`):
  - `RABBITMQ_URL=amqp://localhost:5672`
  - `RABBITMQ_QUEUE=default_queue`
- Puedes registrar más microservicios fácilmente usando el `ClientsModule` de NestJS.

## 📁 Estructura del Proyecto

```
src/
├── common/                  # 🛠️ "Toolbox" Global (Agnóstico al negocio)
│   ├── constants/           # (Tus mensajes, enums globales)
│   ├── decorators/          # (Decoradores globales como @Public, @User) -> MOVIDO DE LA RAÍZ
│   ├── filters/             # (Manejo de excepciones globales)
│   ├── guards/              # (Guards globales como ApiKeyGuard) -> MOVIDO DE LA RAÍZ
│   ├── interceptors/        # (Tu HttpCacheInterceptor)
│   ├── interfaces/          # (Interfaces genéricas de respuesta, paginación)
│   └── messaging/           # (RabbitMQ, Email, Notificaciones)
│   └── utils/               # (Tu formatLog, validadores de fecha)
│
├── config/                  # ⚙️ Configuración de env y librerías (TypeORM, Redis, Logger)
│   ├── cache/
│   ├── database/
│   ├── logger/
│   └── swagger/
│
├── features/                # 📢 AQUÍ "GRITA" LA ARQUITECTURA
│   ├── module_name/         # Manejo de module
│   │   ├── entities/        # Entidades de TypeORM
│   │   ├── dtos/            # DTOs de entrada y salida
│   │   ├── *.controller.ts  # Controladores HTTP
│   │   ├── *.service.ts     # Servicios de aplicación
│   │   ├── *.use-case.ts    # Casos de uso
│   │   └── ...
|
├── shared/                  # 🤝 Cosas compartidas ENTRE features (DTOs, Servicios compartidos)
│   ├── dtos/                # (Ej: PaginationDto)
│   └── infrastructure/      # (Servicios externos compartidos si no son un feature completo)
│
├── app.module.ts
└── main.ts
```

# Create new feature

```
nest g resource features/tasks  --no-spec
```

## Installation

```bash
$ pnpm install
```

## Running the app

```bash
# development
$ pnpm run start

# watch mode
$ pnpm run start:dev

# production mode
$ pnpm run start:prod
```

## 🛡️ Seguridad

- Contraseñas encriptadas con `bcrypt`
- Autenticación JWT segura con expiración configurable
- Roles de usuario personalizables
- Control de sesiones activas y ubicaciones por token
- Uso de UUIDs como claves primarias para evitar predicciones

## 📄 Licencia

Nest está licenciado bajo [MIT](LICENSE).
