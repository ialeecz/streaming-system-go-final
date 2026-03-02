# 🎬 Sistema de Gestión de Streaming en Go

## 📌 Información del Proyecto

- **Asignatura:** Programación Orientada a Objetos
- **Proyecto Final:** Integración de conocimientos de 8 semanas
- **Fecha:** 1 de marzo de 2026
- **Integrantes:**  Kevin Córdova
  
---

## 🎯 Objetivo del Proyecto

Desarrollar una API REST en el lenguaje Go que simule un sistema de gestión de una plataforma de streaming, integrando los conocimientos adquiridos durante el curso como estructuras de datos, funciones, modularización, servicios web y serialización en formato JSON.

---

## 📖 Descripción General

El proyecto consiste en una API desarrollada en Go que permite gestionar usuarios, contenidos y suscripciones de una plataforma de streaming.  

Se implementaron múltiples servicios web que permiten consultar información y registrar nuevos datos mediante solicitudes HTTP.

La comunicación entre el cliente y el servidor se realiza mediante formato JSON.

---

## 🛠 Tecnologías Utilizadas

- Lenguaje **Go (Golang)**
- Servicios Web REST
- Protocolo HTTP
- Serialización JSON
- Control de versiones con Git y GitHub

---

## 🌐 Servicios Web Implementados

| Método | Endpoint | Descripción |
|--------|----------|------------|
| GET | / | Mensaje de bienvenida |
| GET | /usuarios | Lista todos los usuarios |
| GET | /contenido | Lista todos los contenidos |
| GET | /suscripciones | Lista los planes disponibles |
| GET | /reproducir | Simula la reproducción de contenido |
| GET | /login | Simula inicio de sesión |
| POST | /agregar-usuario | Agrega un nuevo usuario |
| POST | /agregar-contenido | Agrega nuevo contenido |

✔ Se implementaron **8 servicios web**, cumpliendo el requisito del proyecto.

---

## 🔄 Serialización JSON

La comunicación de datos entre el servidor y el cliente se realiza mediante serialización JSON utilizando:

```go
json.NewEncoder(w).Encode(...)