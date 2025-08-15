# 📚 Literalura – Gestión de Libros y Autores

**Literalura** es un proyecto desarrollado como parte de un *challenge* de **Alura Latam**.  
La aplicación está construida en **Java** y permite consumir una API de libros, procesar la información obtenida y almacenarla en una base de datos.  

Con Literalura puedes buscar libros por título, listar libros y autores registrados, filtrar autores vivos por año específico y listar libros por idioma.

---

## ✨ Características

- 🔍 **Buscar libros por título**  
  Consulta la API de libros y muestra los detalles del primer resultado encontrado.
- 📚 **Listar libros registrados**  
  Muestra todos los libros guardados en la base de datos.
- 🖋️ **Listar autores registrados**  
  Muestra todos los autores almacenados.
- 📅 **Listar autores vivos por año**  
  Filtra y muestra autores que estaban vivos en un año específico.
- 🌍 **Listar libros por idioma**  
  Filtra los libros registrados según su idioma.

---

## 🗂 Estructura del Proyecto

El proyecto está organizado en paquetes según su responsabilidad:

- **`com.alura.literalura.models`** → Clases de modelo como `Autor` y `Libro`.
- **`com.alura.literalura.repository`** → Interfaces de persistencia como `AutorRepository` y `LibroRepository`.
- **`com.alura.literalura.service`** → Servicios como `ConsumoAPI` y `Conversor` para consumir la API y procesar datos JSON.
- **`com.alura.literalura.principal`** → Clase `Principal` que implementa la lógica del menú y la interacción con el usuario.

---

## 📜 Menú de Opciones

Al ejecutar la aplicación, se presenta un menú interactivo en consola:

| Opción | Descripción |
|--------|-------------|
| **1** | Buscar libros por título |
| **2** | Listar libros registrados |
| **3** | Listar autores registrados |
| **4** | Listar autores vivos en un año determinado |
| **5** | Listar libros por idioma |
| **0** | Salir |

---

## 🛠 Tecnologías Utilizadas

- **Java 17**  
- **Spring Boot**  
- **PostgreSQL**  
- **Hibernate / JPA**  
- **Jackson** para manejo de JSON  
- **Maven** como gestor de dependencias

---

