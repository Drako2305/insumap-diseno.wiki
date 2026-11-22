# Insumap - Sistema Inteligente de Mapeo Corporal y Gestión de Rotación para la Administración de Insulina

![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

El presente repositorio contiene el backend de **Insumap**, una aplicación del sector salud (*mHealth*) para pacientes
con diabetes mellitus insulinodependiente. El sistema reemplaza la memoria del paciente y los registros en papel por
un **mapa corporal 2D** dividido en microzonas: lleva el historial de inyecciones, calcula el tiempo de recuperación
biológica de cada punto de la piel, bloquea las zonas usadas hace poco y sus vecinas, y **sugiere la ubicación óptima**
para la siguiente dosis.

Es un proyecto académico de la materia **Diseño de Software**. Los requisitos del curso son una API REST hecha con
Java y Spring Boot, persistencia en MongoDB y diagramas UML en Visual Paradigm. Se prioriza la programación orientada
a objetos, la arquitectura por capas y las estructuras de datos que pide el caso de estudio.

| | |
|---|---|
| **API desplegada** | https://insumap-diseno.onrender.com |
| **Swagger UI** | https://insumap-diseno.onrender.com/swagger-ui.html |
| **Código fuente** | [Drako2305/insumap-diseno](https://github.com/Drako2305/insumap-diseno) |
| **Historias de usuario** | [Issues del repositorio](https://github.com/Drako2305/insumap-diseno/issues) |

## Índice de la wiki

| Página | Contenido |
|---|---|
| [00. Introducción](00.-Introducción) | Propósito, contexto del problema, convenciones, alcance y referencias |
| [01. Descripción general](01.-Descripción-General) | Vistas arquitectónicas (contexto, funcional, lógica, desarrollo y despliegue) |
| [02. Características del sistema](02.-Características-del-Sistema) | Módulos, requisitos funcionales, historias de usuario y matriz de trazabilidad |
| [03. Requisitos no funcionales](03.-Requisitos-no-Funcionales) | Objetivos, restricciones, RNF, motor de recomendación, datos en MongoDB y pruebas |

## Módulos

- **Pacientes:** registro del paciente, sus cuidadores, su médico tratante y la cuadrícula del mapa.
- **Mapa corporal y recomendación:** semáforo de cada microzona y zona sugerida para la siguiente dosis.
- **Aplicaciones:** registro de inyecciones, advertencias no bloqueantes, deshacer e historial.
- **Cronogramas y recordatorios:** dosis programadas y recordatorios que se confirman, aplazan u omiten.
- **Reportes:** historial en PDF para el médico tratante.

## Stack tecnológico

- **Lenguaje:** Java 21 (LTS)
- **Framework:** Spring Boot 4.2 (Spring Web MVC, Spring Data MongoDB, Validation, Actuator)
- **Base de datos:** MongoDB (local) y MongoDB Atlas (producción)
- **Documentación de la API:** Swagger UI (springdoc)
- **Pruebas:** JUnit 5, Mockito, AssertJ, MockMvc y Postman
- **Despliegue:** Docker en Render
- **Diagramas:** Visual Paradigm

## Problema que resuelve

Un paciente se aplica más de 1.000 inyecciones al año y debe rotar entre abdomen, muslos, brazos y glúteos. De memoria
no es posible recordar los sitios recientes, y por comodidad se termina inyectando siempre en el abdomen. La punción
repetida en un mismo lugar causa **lipodistrofia**: la insulina se absorbe de forma errática y aparecen
hiperglucemias o hipoglucemias graves. Insumap guarda cada aplicación con su microzona exacta y calcula, con un motor
de recomendación, dónde conviene aplicar la siguiente dosis.
