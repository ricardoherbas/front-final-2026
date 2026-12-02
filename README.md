# front-final-2026

Frontend del trabajo final 2026: un sistema de gestión para un servicio de **cuidado de pacientes** (cuidadoras, turnos, tratamientos, partes diarios, pagos y comunicación con familiares). Consume la API del repositorio `back-final-2026`.

Hecho con **React 19**, **TypeScript** y **Vite**.

---

## Índice

1. [Funcionalidades](#1-funcionalidades)
2. [Roles y permisos](#2-roles-y-permisos)
3. [Stack tecnológico](#3-stack-tecnológico)
4. [Requisitos](#4-requisitos)
5. [Instalación](#5-instalación)
6. [Variables de entorno](#6-variables-de-entorno)
7. [Levantar el proyecto](#7-levantar-el-proyecto)
8. [Probar que funciona](#8-probar-que-funciona)
9. [Scripts disponibles](#9-scripts-disponibles)
10. [Estructura del proyecto](#10-estructura-del-proyecto)
11. [Problemas frecuentes](#11-problemas-frecuentes)
12. [Equipo](#12-equipo)

---

## 1. Funcionalidades

| Módulo | Descripción |
|---|---|
| **Autenticación** | Login, registro de familiares, recuperación y restablecimiento de contraseña (JWT). |
| **Inicio** | Panel con estadísticas, partes recientes y pagos por cobrar. |
| **Usuarios** | Alta y administración de usuarios del sistema. |
| **Pacientes** | Alta, ficha, edición y listado de pacientes. |
| **Familiares** | Gestión de familiares de los pacientes. |
| **Vínculos y QR** | Vínculos familiar–paciente, con códigos QR. |
| **Cuidadoras** | Alta, ficha y edición de cuidadoras. |
| **Turnos** | Gestión de turnos de cuidado. |
| **Asignaciones** | Asignación de cuidadoras a pacientes. |
| **Medicamentos** | Catálogo de medicamentos. |
| **Tratamientos** | Tratamientos asociados a cada paciente. |
| **Partes diarios** | Registro diario de la atención de cada paciente. |
| **Pagos** | Registro y cobro de pagos. |
| **Perfil** | Datos del usuario logueado. |
| **Exportación** | Exportación de reportes a Excel desde los listados. |

## 2. Roles y permisos

El acceso a cada pantalla depende del rol. Las rutas y permisos se definen en un único lugar: `src/app/router/routes.config.tsx`.

| Sección | Administrador | Secretaria | Cuidadora | Familiar |
|---|:-:|:-:|:-:|:-:|
| Inicio, Pacientes (ver), Tratamientos (ver), Partes diarios (ver), Perfil | Sí | Sí | Sí | Sí |
| Usuarios, Familiares, Vínculos y QR, Cuidadoras | Sí | Sí | No | No |
| Turnos, Asignaciones, Medicamentos | Sí | Sí | Sí | No |
| Pagos (ver) | Sí | Sí | No | Sí |
| Crear/editar pacientes, tratamientos y pagos | Sí | Sí | No | No |
| Crear/editar partes diarios | Sí | Sí | Sí | No |

> Los roles replican los `verificarRol(...)` del backend.

## 3. Stack tecnológico

- **React 19** + **TypeScript 6**
- **Vite** como bundler y servidor de desarrollo
- **React Router 7** para el enrutamiento (con carga diferida de páginas)
- **TanStack Query** para el manejo de datos del servidor
- **React Hook Form** + **Zod** para formularios y validaciones
- **Axios** como cliente HTTP
- **qrcode.react** para los códigos QR
- **ESLint** + **Husky** (el lint corre en cada commit)
- **Docker** + **Nginx** para producción

## 4. Requisitos

| Herramienta | Modo desarrollo | Docker |
|---|---|---|
| Git | Sí | Sí |
| Node.js 22 o superior y npm | Sí | No |
| Docker | No | Sí |

> **Antes de empezar:** el backend tiene que estar levantado. Seguí el README de `back-final-2026` y anotá la URL donde queda disponible (por ejemplo `http://localhost:3000`).

## 5. Instalación

```bash
git clone https://github.com/ricardoherbas/front-final-2026.git
cd front-final-2026
```

## 6. Variables de entorno

| Variable | Obligatoria | Descripción |
|---|---|---|
| `VITE_API_URL` | Sí (ver nota) | URL donde corre el backend, **sin `/api` al final**. El frontend agrega `/api` automáticamente. |

Esa URL se abre desde el navegador de quien usa la aplicación, así que tiene que ser accesible desde ese navegador.

| Dónde corre el backend | Valor de `VITE_API_URL` |
|---|---|
| En tu misma máquina, puerto 3000 | `http://localhost:3000` |
| En otra máquina de la red | `http://192.168.1.50:3000` |
| En un servidor con dominio | `https://api.midominio.com` |

Reglas:

- Sin barra final y sin `/api`. Correcto: `http://localhost:3000`. Incorrecto: `http://localhost:3000/api` o `http://localhost:3000/`.
- Si no se define, el frontend usa `http://localhost:3000` por defecto.
- Vite lee la variable **al iniciar o al compilar**. Si la cambiás, reiniciá `npm run dev` o reconstruí la imagen.

El backend también necesita conocer la URL de este frontend en su variable `FRONTEND_URL` (se usa para armar el enlace de recuperación de contraseña). Debe coincidir con la URL donde abras el frontend, por ejemplo `http://localhost:5173` en desarrollo.

## 7. Levantar el proyecto

### Opción A: modo desarrollo

```bash
# 1. Instalar dependencias
npm install

# 2. Crear el archivo .env
cp .env.example .env

# 3. Iniciar el servidor de desarrollo
npm run dev
```

(El repositorio incluye un `.npmrc` con `legacy-peer-deps=true`; se aplica solo.)

Editá `.env` con la URL de tu backend:

```env
VITE_API_URL=http://localhost:3000
```

Abrí en el navegador la dirección que muestra la consola, normalmente **http://localhost:5173**.

### Opción B: con Docker

El `Dockerfile` compila la aplicación (Node 22) y la sirve con Nginx en el puerto 80 del contenedor.

```bash
# Construir la imagen
docker build -t front-final-2026 .

# Ejecutar el contenedor
docker run -d --name front_final_app -p 5173:80 front-final-2026
```

Abrí **http://localhost:5173** (podés cambiar `5173` por otro puerto libre).

Para detenerlo y eliminarlo:

```bash
docker stop front_final_app && docker rm front_final_app
```

> **Limitación actual con Docker:** `VITE_API_URL` se incorpora a la app en el momento de **compilar**, y el `Dockerfile` no recibe esa variable (además, `.dockerignore` excluye el `.env`). Por eso la imagen siempre apunta a `http://localhost:3000`. Funciona si el backend corre en la misma máquina, en el puerto `3000`. Si está en otra URL, usá la Opción A o ajustá el `Dockerfile` para aceptar `VITE_API_URL` como argumento de build.

### Despliegue en Vercel

El repo incluye `vercel.json` con la redirección de todas las rutas a `index.html`, necesaria para que funcione el enrutado del lado del cliente. Recordá definir `VITE_API_URL` en las variables de entorno del proyecto en Vercel.

## 8. Probar que funciona

1. Con el backend levantado, abrí el frontend en el navegador.
2. Entrá a `/login`.
3. Iniciá sesión con el **email y la contraseña del administrador inicial**, definidos en `ADMIN_EMAIL` y `ADMIN_PASSWORD` del `.env` de `back-final-2026` (el administrador se crea con `npm run seed`; ver ese README).

## 9. Scripts disponibles

```bash
npm run dev         # servidor de desarrollo (Vite)
npm run build       # chequea tipos y genera la versión de producción en dist/
npm run preview     # sirve dist/ localmente para probar la compilación
npm run typecheck   # revisa los tipos con TypeScript
npm run lint        # revisa el código con ESLint
```

Husky ejecuta `npm run lint` antes de cada commit.

## 10. Estructura del proyecto

```
src/
├── app/                  # Configuración de la app
│   ├── App.tsx
│   ├── providers.tsx
│   └── router/           # Rutas, ProtectedRoute y config de permisos
├── core/                 # Lógica transversal
│   ├── api/              # Cliente HTTP (Axios), errores, paginación, reportes
│   ├── auth/             # AuthProvider, useAuth, manejo del token
│   ├── permissions/      # Roles
│   └── types/            # Tipos compartidos
├── features/             # Un directorio por módulo
│   ├── asignaciones/
│   ├── auth/
│   ├── cuidadoras/
│   ├── familiares/
│   ├── inicio/
│   ├── medicamentos/
│   ├── pacientes/
│   ├── pagos/
│   ├── partes-diarios/
│   ├── perfil/
│   ├── personas/
│   ├── tratamientos/
│   ├── turnos/
│   ├── usuarios/
│   └── vinculos-familiares/
├── shared/               # Componentes reutilizables (DataTable, FormField, Header, ...)
└── main.tsx
```

Cada módulo de `features/` sigue la misma organización interna:

```
<modulo>/
├── adapters/       # Transforman datos de la API al formato del front
├── components/     # Formularios y modales del módulo
├── hooks/          # Hooks de datos (TanStack Query)
├── interfaces/     # Tipos TypeScript
├── pages/          # Pantallas (listado, detalle, formulario)
├── services/       # Llamadas a la API
└── validators/     # Esquemas Zod
```

El alias `@` apunta a `src/` (por ejemplo `import { ... } from '@/core/auth/useAuth'`).

## 11. Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| Error de red o `Network Error` al iniciar sesión | El backend no está levantado o `VITE_API_URL` no apunta a él. Verificá la URL en el navegador y reiniciá `npm run dev` tras cambiar el `.env`. |
| Las peticiones van a `.../api/api/...` | `VITE_API_URL` termina en `/api`. Quitalo. |
| Cambié `.env` y no se nota | Vite lee el `.env` al iniciar. Detené y volvé a ejecutar `npm run dev` (o reconstruí la imagen). |
| El enlace de recuperación de contraseña no abre esta app | `FRONTEND_URL` del backend no coincide con la URL real del frontend. |
| `401 Email o contraseña incorrectos` | El administrador no fue creado (falta `npm run seed` en el backend) o las credenciales no coinciden con `ADMIN_*`. |
| Al recargar una ruta aparece 404 | En Docker, `nginx.conf` ya redirige todo a `index.html`. En otros hostings configurá esa redirección (en Vercel ya está en `vercel.json`). |
| `port is already allocated` | Usá otro puerto en `-p <puerto>:80`. |
| Me desloguea solo | El token venció o es inválido (el front cierra la sesión ante un `401`). Volvé a iniciar sesión. |

## 12. Equipo

Proyecto desarrollado por **Ricardo Herbas**, **Celina Vega** y **Gonzalo Herrera**.