# Sistema de Gestión de Base de Datos para un Video Club

Base de datos relacional desarrollada en **SQL Server** para la administración integral de un video club, gestionando películas, cintas físicas, socios, préstamos y lista de espera.

## 📋 Descripción

Este proyecto consiste en el diseño e implementación de una base de datos relacional orientada a resolver las necesidades operativas de un video club. El modelo distingue entre el catálogo de **películas** y las **cintas físicas** disponibles de cada una, permite registrar **socios**, controlar **préstamos** con sus fechas de entrega y devolución, y gestionar una **lista de espera** cuando una película no tiene cintas disponibles.

## 🛠️ Tecnologías utilizadas

- **SQL Server**
- **T-SQL**
- **Diseño relacional**

## 🗂️ Modelo relacional

El sistema está compuesto por las siguientes tablas:

| Tabla | Descripción | Campos principales |
|---|---|---|
| **Peliculas** | Catálogo de títulos del video club | `PeliculaID` (PK), `Titulo`, `Genero`, `Director`, `Actores` |
| **Cintas** | Copias físicas disponibles de cada película | `CintaID` (PK), `PeliculaID` (FK), `Estado` |
| **Socios** | Clientes registrados en el video club | `SocioID` (PK), `Nombre`, `Direccion`, `Telefono`, `DirectoresFavoritos`, `ActoresFavoritos`, `GenerosPreferencia` |
| **Prestamos** | Registro de préstamos de cintas a socios | `PrestamoID` (PK), `SocioID` (FK), `CintaID` (FK), `FechaPrestamo`, `FechaDevolucion`, `EstadoFicha` |
| **ListaEspera** | Solicitudes de socios cuando una película no está disponible | `EsperaID` (PK), `PeliculaID` (FK), `SocioID` (FK), `FechaSolicitud` |

## 🔗 Relaciones del modelo

- Una **Película** puede tener varias **Cintas** (copias físicas) asociadas.
- Un **Socio** puede realizar varios **Préstamos**, y una **Cinta** puede estar involucrada en varios préstamos a lo largo del tiempo (uno a la vez según su estado).
- Un **Socio** puede anotarse en la **Lista de Espera** de varias **Películas**, y una película puede tener varios socios esperando por ella.

## ✨ Funcionalidades principales

- Administración del catálogo de películas (título, género, director, actores)
- Control del inventario físico mediante las cintas y su estado (disponible, prestada, dañada, etc.)
- Registro y gestión de socios, incluyendo sus preferencias
- Control de préstamos y devoluciones con seguimiento de fechas
- Lista de espera para películas sin cintas disponibles

## 🚀 Cómo usar este proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Alexaimy-Alvarez28/BASE-DE-DATOS---VIDEO-CLUB-.git
   ```
2. Abre **SQL Server Management Studio (SSMS)**.
3. Ejecuta el script de creación de la base de datos incluido en el repositorio.
4. Verifica que las tablas, relaciones y datos de prueba se hayan creado correctamente.
5. Prueba las consultas y procedimientos incluidos para validar el funcionamiento del sistema.

## 📌 Requisitos

- SQL Server (2016 o superior recomendado)
- SQL Server Management Studio (SSMS) u otra herramienta de administración compatible

## 👩‍💻 Autora

**Joydelina Álvarez**
Estudiante de Ingeniería de Software — Universidad del Caribe
[GitHub](https://github.com/Alexaimy-Alvarez28)

## 📄 Licencia

Este proyecto fue desarrollado con fines académicos.
