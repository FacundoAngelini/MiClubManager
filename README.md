# MiClubManager

Aplicación de consola en Java para gestionar un club deportivo. Trabajo final académico, hecho en equipo de tres personas (2025).

## Qué permite hacer

Cada usuario se registra con su DNI, su nombre y un rol, y ve el menú de ese rol:

| Rol | Funciones |
| :--- | :--- |
| **Plantel** | Jugadores, cuerpo técnico, partidos y estadísticas. |
| **Presupuesto** | Fondos, transacciones, salarios, mantenimiento del estadio y compra o venta de jugadores. |
| **General del club** | Socios, estadios, inventario y stock. |

## Tecnologías y conceptos

- Java, con programación orientada a objetos: herencia, interfaces y enums.
- Excepciones propias para los errores de negocio, como fondos insuficientes o elementos duplicados.
- Datos guardados en archivos JSON.

## Estructura

El código está en `tp final/src`:

- `Clase/Main`: punto de entrada (`Main.java`).
- `Clase/Menus`: menús de cada rol.
- `Clase/Gestiones`: lógica de cada módulo.
- `Clase/Json`: lectura y escritura de archivos.
- `exeptions`: excepciones propias.

## Cómo ejecutarlo

1. Clonar el repositorio y abrirlo en IntelliJ IDEA.
2. Agregar la librería `org.json` a las dependencias del proyecto.
3. Ejecutar `Main.java`, en `tp final/src/Clase/Main`.
