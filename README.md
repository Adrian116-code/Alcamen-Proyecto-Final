<div align="center">

<img src="app/src/main/ic_launcher-playstore.png" alt="Logo de Almacén Hipercorp" width="120">

# Almacén Hipercorp

**Aplicación Android para la gestión de inventario, solicitudes y despachos de un almacén con varias sedes.**

![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white)
![Room](https://img.shields.io/badge/Room-2.6.1-4285F4)
![Material 3](https://img.shields.io/badge/Material-3-6750A4?logo=materialdesign&logoColor=white)

</div>

## Descripción

Almacén Hipercorp organiza el trabajo de un almacén en tres roles: **administrador**, **jefe de almacén** y **operario**. Cada uno entra a su propio panel y ve solo las opciones de su trabajo. La información se guarda en el propio dispositivo con Room (SQLite), por lo que la app funciona sin conexión a internet.

## Contenido

- [Funcionalidades por rol](#funcionalidades-por-rol)
- [Capturas](#capturas)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Base de datos](#base-de-datos)
- [Instalación](#instalación)
- [Acceso de prueba](#acceso-de-prueba)
- [Generar el APK](#generar-el-apk)
- [Autor](#autor)

## Funcionalidades por rol

| Rol | Qué puede hacer |
| --- | --- |
| **Administrador** | Ver el total de usuarios, productos y sedes. Registrar, listar, modificar y eliminar cada uno de ellos. |
| **Jefe de almacén** | Ver el total de solicitudes y proveedores. Aprobar o eliminar solicitudes, gestionar proveedores y consultar los despachos. |
| **Operario** | Consultar el stock de los productos, registrar ingresos y salidas, y crear solicitudes. |

Al registrar una salida, la app comprueba que haya stock suficiente. Si lo hay, descuenta la cantidad y guarda el despacho a la sede elegida en una misma transacción.

## Capturas

> Pantallas recreadas a partir de los layouts XML del proyecto, con datos de ejemplo.

### Inicio de sesión y administrador

| Inicio de sesión | Panel del administrador | Gestión de productos | Insertar producto |
| :---: | :---: | :---: | :---: |
| <img src="docs/capturas/01-login.png" width="200" alt="Inicio de sesión"> | <img src="docs/capturas/02-panel-administrador.png" width="200" alt="Panel del administrador"> | <img src="docs/capturas/03-gestion-productos.png" width="200" alt="Gestión de productos"> | <img src="docs/capturas/04-insertar-producto.png" width="200" alt="Formulario para insertar un producto"> |

### Jefe de almacén

| Panel del jefe | Solicitudes |
| :---: | :---: |
| <img src="docs/capturas/05-panel-jefe.png" width="200" alt="Panel del jefe de almacén"> | <img src="docs/capturas/06-solicitudes.png" width="200" alt="Listado de solicitudes"> |

### Operario

| Panel del operario | Movimientos | Salida de productos | Insertar solicitud |
| :---: | :---: | :---: | :---: |
| <img src="docs/capturas/07-panel-operario.png" width="200" alt="Panel del operario con el stock"> | <img src="docs/capturas/08-movimientos.png" width="200" alt="Menú de ingreso y salida de productos"> | <img src="docs/capturas/09-salida-productos.png" width="200" alt="Formulario de salida de productos"> | <img src="docs/capturas/10-insertar-solicitud.png" width="200" alt="Formulario para insertar una solicitud"> |

## Tecnologías

| Componente | Versión |
| --- | --- |
| Lenguaje | Java 11 |
| Interfaz | XML, ConstraintLayout 2.2.1, RecyclerView y Material Components 1.13.0 (tema Material 3) |
| Base de datos local | Room 2.6.1 |
| Compilación | Gradle 9.3.1 (Kotlin DSL) y Android Gradle Plugin 9.1.1 |
| SDK de Android | Mínimo 24 (Android 7.0), objetivo 36 |

## Estructura del proyecto

```text
app/src/main/
├── java/com/example/alcamenproyectofinal/
│   ├── MainActivity.java   # Inicio de sesión y acceso según el rol
│   ├── Adaptador/          # Adaptadores de los RecyclerView
│   ├── Datos/              # AppDatabase (configuración de Room)
│   ├── Interfaces/         # DAO con las consultas
│   ├── Modelo/             # Entidades de la base de datos
│   └── Vista/              # Pantallas (Activities)
└── res/
    ├── layout/             # Diseño de pantallas y elementos de lista
    ├── drawable/           # Iconos y formas
    └── values/             # Textos, colores y temas
```

## Base de datos

La base de datos local se llama `hipercorp_db` y contiene estas tablas:

| Tabla | Contenido |
| --- | --- |
| `Usuarios` | Datos personales, rol y credenciales |
| `Productos` | Nombre, descripción, ubicación, proveedor y stock |
| `Proveedores` | Razón social, contacto y teléfono |
| `Sedes` | Nombre y dirección |
| `Solicitudes` | Producto, operario, fecha y estado |
| `Detalle_Solicitudes` | Producto y cantidad de cada solicitud (definida, todavía sin uso en las pantallas) |
| `Despachos_Sede` | Producto, cantidad y sede de destino |

## Instalación

### Requisitos

- Android Studio compatible con Android Gradle Plugin 9.1.1
- JDK 21, la versión que el proyecto configura para Gradle
- Android SDK 36.1
- Un emulador o un dispositivo con Android 7.0 (API 24) o superior

### Pasos

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Adrian116-code/Alcamen-Proyecto-Final.git
   ```

2. En Android Studio, selecciona **Open** y elige la carpeta del proyecto.
3. Espera a que termine la sincronización de Gradle.
4. Elige un emulador o dispositivo y pulsa **Run** (`Shift + F10`).

## Acceso de prueba

| Rol | Usuario | Contraseña |
| --- | --- | --- |
| Administrador | `admin` | `1234` |
| Jefe y operario | Los que registre el administrador en **Usuarios** | La asignada al registrarlos |

La pantalla de inicio incluye también los botones **Admin**, **Jefe** y **Operario**, que abren cada panel directamente para hacer pruebas.

La base de datos empieza vacía. Para probar el flujo completo, registra primero proveedores, sedes, productos y usuarios. Después, da stock a los productos desde **Movimientos > Ingreso Productos**.

## Generar el APK

En Android Studio, abre **Build > Build Bundle(s) / APK(s) > Build APK(s)**, o ejecuta en la raíz del proyecto:

```bash
sh gradlew assembleDebug
```

En Windows usa `gradlew.bat assembleDebug`. El archivo se genera en `app/build/outputs/apk/debug/app-debug.apk`.

## Autor

**Adrian** · [@Adrian116-code](https://github.com/Adrian116-code)
