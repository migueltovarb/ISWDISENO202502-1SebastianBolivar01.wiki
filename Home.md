# 🏠 Wiki de Portafolio: Diseño de Software (ISW 2025-02)

**Estudiante:** Juan Sebastian Bolivar Cabrera  
**Periodo:** Mayo 2024 - Actualidad  
**Universidad Cooperativa de Colombia**

---

## 🚀 Resumen del Proyecto

Este portafolio documenta la progresión técnica en el desarrollo de software, abarcando desde la lógica de programación fundamental hasta la construcción de APIs RESTful robustas con arquitecturas modernas.

---

## 📂 Módulos y Actividades

### 1️⃣ Fundamentos de Lógica (Actividades 1 y 2)
Ejercicios introductorios enfocados en algoritmos, estructuras de control y manejo de arreglos/matrices.

* **📊 Sistema de Asistencia**
    * *Descripción:* Control de asistencia para 4 estudiantes durante 5 días usando matrices. Genera reportes de ausencias y asistencia perfecta.
    * 📂 [Ver Código Fuente](Actividad_1/asistencia/src/asistencia/Asistencia_Estudiantes.java)

* **🛍️ Tienda de Descuentos**
    * *Descripción:* Algoritmo comercial que aplica reglas de negocio (descuentos por tipo de producto y volumen de compra) usando vectores.
    * 📂 [Ver Código Fuente](Actividad_2/Tienda/src/Tienda_Descuento/TiendaDescuento.java)

### 2️⃣ Modelado y Arquitectura (Actividad 2)
Análisis de requisitos y diseño de sistemas mediante diagramas de componentes y modularización.

* **Casos de Estudio:**
    * 🏥 **Centro Médico:** Gestión de citas e historia clínica.
    * 🚚 **App de Entregas:** Logística y tracking en tiempo real.
    * 📚 **Biblioteca Escolar:** Préstamos e inventario.
* 📄 [Descargar Documento de Análisis](Actividad_2.docx)

### 3️⃣ Programación Orientada a Objetos - POO (Actividad 3)
Implementación de los pilares de la POO: Encapsulamiento, Constructores y Sobrecarga.

| Proyecto | Descripción | Enlace |
| :--- | :--- | :--- |
| **Factura** | Cálculo de totales y gestión de ítems de venta. | [Ver Código](Actividad_3/ProyectoFactura/src/paqueteFactura/factura.java) |
| **Empleado** | Gestión salarial con aumentos porcentuales. | [Ver Código](Actividad_3/proyectoEmpleado/src/paqueteEmpleado/empleado.java) |
| **Cuenta** | Simulación bancaria (Débito, Crédito, Transferencia). | [Ver Código](Actividad_3/proyectoCuenta/src/paqueteCuenta/cuenta.java) |
| **Libro & Autor** | Composición de objetos y relaciones básicas. | [Ver Código](Actividad_3/proyectoLibro/src/paqueteLibro/libro.java) |
| **Círculo** | Geometría y uso de la clase `Math`. | [Ver Código](Actividad_3/proyectoCirculo/src/paqueteCirculo/circulo.java) |

### 4️⃣ Relaciones entre Clases (Actividad 4)
Diseño de sistemas con relaciones de asociación y agregación (1 a muchos).

* **🍽️ Sistema de Pedidos de Restaurante**
    * Modelado de `Cliente`, `Pedido` y `PlatosMenu`.
    * Uso de `Enums` para tipificar los platos (Entrada, Plato Fuerte, etc.).
    * 📂 [Explorar Código](Actividad_4/sistemaPedidosRestaurante/src/paqueteSistemaPedidosRestaurante)
    * 📄 [Ver Diagrama de Clases](Actividad_4/Diagrama%20de%20clases.docx)

---

## 🏆 Evaluaciones y Proyectos Finales

### 🐾 Sistema Veterinario (Evaluación de Diseño)
Diseño orientado a objetos para la gestión clínica de mascotas.
* **Características:** Historial médico con listas (`List<TipoControl>`), relación `Dueño`-`Mascota`.
* **Modelo:** [Ver Clase Mascota](Evaluacion_diseño_clases/veterinaria/src/paqueteVeterinaria/Mascota.java) | [Ver Diagrama](Evaluacion_diseño_clases/Veterinaria.jpg)

### 🚗 API REST de Vehículos (Spring Boot)
Backend moderno implementando una arquitectura de microservicios.
* **Tecnologías:** Java 21, Spring Boot 4, MongoDB.
* **Arquitectura:**
    * `Controller`: Endpoints REST.
    * `Service`: Lógica de negocio y validaciones.
    * `Repository`: Persistencia en MongoDB.
    * `DTO`: Transferencia de datos segura.
* 📂 [Ver Estructura del Proyecto](Evaluacion/API-Vehiculos/src/main/java/com/vehiculos)

---
