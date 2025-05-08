# Estructura técnica del proyecto

## Lenguaje y herramientas

- Kotlin
- Gradle
- Proyecto en consola (sin interfaz gráfica)

## Arquitectura

- *Modelo de dominio*: Clases como Gasto, Ingreso, Usuario, etc.
- *Servicios*: Lógica de negocio para manejar transacciones, informes, etc.
- *Controlador*: Entrada principal desde main, gestión del flujo de la aplicación.
- *DAO (futuro)*: Preparado para separar acceso a datos si se integra persistencia.

## Organización del código

src/

└── main/

└── kotlin/

├── models/

├── services/

└── Main.kt