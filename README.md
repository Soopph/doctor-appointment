# 🩺 Doctor Appointment API – Backend en Spring Boot

- API REST modular para la gestión de doctores, categorías médicas y futuras citas, desarrollada con una arquitectura clara basada en controladores, servicios, repositorios, DTOs y mappers.
Diseñada para escalar hacia una plataforma completa de citas médicas.
---

## 🚀 Tecnologías utilizadas

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- SQL Server
- Lombok
- DTO + Mapper Pattern
- Maven
---

## 🏛️ Arquitectura del Proyecto

El proyecto sigue una arquitectura por capas limpia y mantenible, como se ve en tu captura:
```bash
src/main/java/com.example.doctorAppointmentAPI
│
├── config/                 → Configuraciones globales
│
├── controller/             → Capa de entrada (REST)
│     ├── CategoryController
│     └── DoctorController
│
├── dto/                    → Objetos de transferencia
│     ├── CategoryDto
│     └── DoctorDto
│
├── entity/                 → Modelos/JPA Entities
│     ├── Category
│     └── Doctor
│
├── mapper/                 → Mappers Entity <-> DTO
│     ├── CategoryMapper
│     └── DoctorMapper
│
├── repository/             → Acceso a datos
│     ├── CategoryRepository
│     └── DoctorRepository
│
└── service/                → Lógica de negocio
      ├── CategoryService
      └── DoctorService
```
---

## ✔ Por qué esta arquitectura es profesional

- Los controladores solo manejan solicitudes.
- La lógica de negocio vive en los servicios.
- El acceso a base de datos queda aislado en los repositorios.
- Los DTO evitan exponer entidades directamente.
- Los mappers limpian la conversión entre capas.
---

## 📌 Endpoints principales

🗂 Categorías Médicas (/api/categories):
  
- Método	Endpoint	Descripción

- GET	/api/categories	Listar categorías

- GET	/api/categories/{id}	Obtener por ID

- POST	/api/categories	Crear categoría

- PUT	/api/categories/{id}	Actualizar categoría

- DELETE	/api/categories/{id}	Eliminar categoría


👨‍⚕️ Doctores (/api/doctors):
  
- Método	Endpoint

- GET	/api/doctors

- GET	/api/doctors/{id}

- POST	/api/doctors

- PUT	/api/doctors/{id}

- DELETE	/api/doctors/{id}



## ▶️ Ejemplos de request (JSON)
Crear categoría
{
  "name": "Cardiología",
  "description": "Especialidad del corazón"
}

Crear doctor
{
  "name": "Dr. Juan Pérez",
  "specialty": "Cardiología",
  "categoryId": 1
}

---

## ⚙️ Instalación y configuración
1. Clonar repositorio
```bash
git clone https://github.com/SophxDev/Doctor-Appointment-API.git
```

2. Ir al proyecto
cd api

3. Crear base de datos SQL Server
CREATE DATABASE DB_DoctorAppointment;

4. Configurar credenciales en application.properties:
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=DB_DoctorAppointment
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

---

## ▶️ Ejecutar el proyecto
```bash
mvn spring-boot:run
```
---

## 🚧 Próximas mejoras sugeridas

- Autenticación con JWT
- Sistema de citas
- Filtros de doctores (rating, ciudad, experiencia)
- Validaciones con Hibernate Validator
- Manejo global de errores (ControllerAdvice)

---


## 👩‍💻 Autora

SophxDev

Software Developer & QA Automation

💼 Linkedin: https://www.linkedin.com/in/jaquelineespino/

🔗 GitHub: https://github.com/SophxDev

---
