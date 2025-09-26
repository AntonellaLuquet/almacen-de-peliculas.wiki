# Planificación de Sprints

A continuación se presenta la asignación de tareas a los diferentes sprints según la planificación solicitada. Las tareas se agrupan y distribuyen considerando la lógica de avance del proyecto y la naturaleza de cada actividad.

---

## Sprint 1 (27/08/2025 - 09/09/2025)
**Enfoque:** Diseño de arquitectura, diagramas UML, configuración de repositorio.

**Tareas:**
- T1. Revisión de requerimientos y casos de uso.
- T2. Modelado de clases y base de datos (ERD).
- T3. Refinar historias de usuario con criterios de aceptación.
- T4. Definición de arquitectura frontend (React) y backend (Java + API REST).
- T5. Diseño de la base de datos relacional.
- T6. Diseño de interfaces de usuario (wireframes).
- T7. Diseño de seguridad (roles, autenticación y autorización).

---

## Sprint 2 (10/09/2025 - 23/09/2025)
**Enfoque:** Implementación de estructura básica de UI y módulos principales.

**Tareas:**
- T8. Definir el Archivo de Arquitectura - Integración con IA.
- T9. Desarrollo de módulo de gestión de usuarios.
- T10. Implementación del catálogo de películas (listado, búsqueda, detalle).
- T11. Desarrollo del carrito de compras.

---

## Sprint 3 (24/09/2025 - 07/10/2025)
**Enfoque:** Implementación de la lógica principal.

**Tareas:**
- T12. Implementación del procesamiento de compras (validación, registro, confirmación).
- T13. Desarrollo del panel de administración y CRUD de películas.

---

## Sprint 4 (08/10/2025 - 21/10/2025)
**Enfoque:** Integración funcional y gráfica de los componentes.

**Tareas:**
- T14. Integración del backend con frontend.
- T15. Envío automático de correos de confirmación.

---

## Sprint 5 (22/10/2025 - 04/11/2025)
**Enfoque:** Implementación de funcionalidades restantes y condiciones finales.

**Tareas:**
- T16. Pruebas unitarias en backend (servicios y repositorios).
- T17. Pruebas de integración frontend-backend.
- T18. Pruebas funcionales de los flujos principales (registro, compra).
- T19. Pruebas de usabilidad y validación con usuarios.

---

## Ajustes (05/11/2025 - 11/11/2025)
**Enfoque:** Correcciones finales y pruebas generales.

**Tareas:**
- T20. Configuración de entorno de despliegue (servidor académico).
- T21. Documentación técnica (API, arquitectura, manual de instalación).
- T22. Manual de usuario final.

---

**Notas:**
- La asignación de tareas busca asegurar una progresión lógica y continua, permitiendo revisiones y ajustes en cada etapa.
- Las pruebas y la documentación se concentran en los últimos sprints para garantizar calidad y facilitar la entrega final.

---
## 🌐 Diagrama de dependencias

```mermaid
graph LR
  %% =======================
  %% Fase 7.1 - Análisis
  subgraph F7_1_Analisis["Fase 7.1 - Análisis"]
    style F7_1_Analisis fill:#e0f7fa,stroke:#000,stroke-width:1px
    T1[T1 - Revisión de requerimientos]
    T2[T2 - Modelado ERD]
    T3[T3 - Refinar historias]
  end

  T1 --> T2
  T1 --> T3

  %% =======================
  %% Fase 7.2 - Diseño
  subgraph F7_2_Diseno["Fase 7.2 - Diseño"]
    style F7_2_Diseno fill:#f1f8e9,stroke:#000,stroke-width:1px
    T4[T4 - Arquitectura frontend/backend]
    T5[T5 - Diseño BD]
    T6[T6 - Wireframes]
    T7[T7 - Diseño seguridad]
  end

  T2 --> T4
  T3 --> T6
  T1 --> T7
  T4 --> T7
  T2 --> T5

  %% =======================
  %% Fase 7.3 - Implementación / Sprint 2
  subgraph F7_3_Implementacion["Fase 7.3 - Implementación"]
    style F7_3_Implementacion fill:#fff3e0,stroke:#000,stroke-width:1px
    T8[T8 - Definir Archivo Arquitectura - Integración IA]
    T9[T9 - Gestión de usuarios]
    T10[T10 - Catálogo de películas]
    T11[T11 - Carrito de compras]
    T12[T12 - Procesamiento compras]
    T13[T13 - CRUD películas]
    T14[T14 - Integración backend-frontend]
    T15[T15 - Envío automático de correos]
  end

  %% Dependencias
  T4 --> T8
  T8 --> T9
  T5 --> T9
  T7 --> T9

  T4 --> T10
  T5 --> T10
  T9 --> T11
  T10 --> T11

  T5 --> T13
  T9 --> T13
  T8 --> T13
  T10 --> T13
  T11 --> T13

  T12 --> T15
  T11 --> T12
  T13 --> T14
  T12 --> T14

  %% =======================
  %% Fase 7.4 - Pruebas
  subgraph F7_4_Pruebas["Fase 7.4 - Pruebas"]
    style F7_4_Pruebas fill:#fce4ec,stroke:#000,stroke-width:1px
    T16[T16 - Pruebas unitarias]
    T17[T17 - Pruebas integración]
    T18[T18 - Pruebas funcionales]
    T19[T19 - Pruebas de usabilidad]
  end

  T9 --> T16
  T10 --> T16
  T11 --> T16
  T12 --> T16
  T13 --> T16

  T14 --> T17
  T13 --> T17
  T16 --> T18
  T6 --> T19
  T18 --> T19

  %% =======================
  %% Fase 7.5 - Despliegue y Documentación
  subgraph F7_5_Despliegue["Fase 7.5 - Despliegue y Documentación"]
    style F7_5_Despliegue fill:#ede7f6,stroke:#000,stroke-width:1px
    T20[T20 - Configuración entorno despliegue]
    T21[T21 - Documentación técnica]
    T22[T22 - Manual usuario]
  end

  T14 --> T20
  T17 --> T20
  T4 --> T21
  T5 --> T21
  T14 --> T21
  T6 --> T22
  T19 --> T22

  %% =======================
  %% Estilos generales
  classDef fase fill:#ffffff,stroke:#000,stroke-width:1px;

```
## 🔹 Camino crítico

Este es el flujo que determina la duración mínima del proyecto, siguiendo tareas que no pueden retrasarse:

T1 → T2 → T4 → T7 → T8 → T10 → T11 → T13 → T14 → T19

Empieza en Revisión de requerimientos (T1)

Termina en Despliegue (T19)

Son todas tareas donde cualquier retraso afecta la fecha final.


```mermaid
graph LR
  %% =======================
  %% Fase 7.1 - Análisis
  subgraph F7_1_Analisis["Fase 7.1 - Análisis"]
    style F7_1_Analisis fill:#e0f7fa,stroke:#000,stroke-width:1px
    T1[T1 - Revisión de requerimientos]:::crit
    T2[T2 - Modelado ERD]:::crit
    T3[T3 - Refinar historias]:::fase
  end

  T1 --> T2
  T1 --> T3

  %% =======================
  %% Fase 7.2 - Diseño
  subgraph F7_2_Diseno["Fase 7.2 - Diseño"]
    style F7_2_Diseno fill:#f1f8e9,stroke:#000,stroke-width:1px
    T4[T4 - Arquitectura frontend/backend]:::crit
    T5[T5 - Diseño BD]:::fase
    T6[T6 - Wireframes]:::fase
    T7[T7 - Diseño seguridad]:::crit
  end

  T2 --> T4
  T3 --> T6
  T1 --> T7
  T4 --> T7
  T2 --> T5

  %% =======================
  %% Fase 7.3 - Implementación / Sprint 2
  subgraph F7_3_Implementacion["Fase 7.3 - Implementación"]
    style F7_3_Implementacion fill:#fff3e0,stroke:#000,stroke-width:1px
    T8[T8 - Definir Archivo Arquitectura - IA]:::crit
    T9[T9 - Gestión de usuarios]:::crit
    T10[T10 - Catálogo de películas]:::fase
    T11[T11 - Carrito de compras]:::crit
    T12[T12 - Procesamiento compras]:::crit
    T13[T13 - CRUD películas]:::crit
    T14[T14 - Integración backend-frontend]:::crit
    T15[T15 - Envío automático de correos]:::fase
  end

  T4 --> T8
  T8 --> T9
  T5 --> T9
  T7 --> T9
  T4 --> T10
  T5 --> T10
  T9 --> T11
  T10 --> T11
  T11 --> T12
  T9 --> T13
  T10 --> T13
  T11 --> T13
  T12 --> T13
  T13 --> T14
  T12 --> T15
  T11 --> T12

  %% =======================
  %% Fase 7.4 - Pruebas
  subgraph F7_4_Pruebas["Fase 7.4 - Pruebas"]
    style F7_4_Pruebas fill:#fce4ec,stroke:#000,stroke-width:1px
    T16[T16 - Pruebas unitarias]:::crit
    T17[T17 - Pruebas integración]:::crit
    T18[T18 - Pruebas funcionales]:::crit
    T19[T19 - Pruebas de usabilidad]:::fase
  end

  T9 --> T16
  T10 --> T16
  T11 --> T16
  T12 --> T16
  T13 --> T16
  T14 --> T17
  T13 --> T17
  T16 --> T18
  T6 --> T19
  T18 --> T19

  %% =======================
  %% Fase 7.5 - Despliegue y Documentación
  subgraph F7_5_Despliegue["Fase 7.5 - Despliegue y Documentación"]
    style F7_5_Despliegue fill:#ede7f6,stroke:#000,stroke-width:1px
    T20[T20 - Configuración entorno despliegue]:::crit
    T21[T21 - Documentación técnica]:::fase
    T22[T22 - Manual usuario]:::fase
  end

  T14 --> T20

  %% =======================
  %% Estilos
  classDef crit fill:#ffa726,stroke:#f4511e,stroke-width:2px;
  classDef fase fill:#ffffff,stroke:#000,stroke-width:1px;

```


# Historias de Usuario vs Tareas y Fases

| Historia de Usuario | Tarea(s) asociada(s) | Fase |
|-------------------|--------------------|------|
| HU1 – Registro y autenticación | T1, T4, T7, T9 | Análisis / Diseño / Implementación |
| HU2 – Navegación y búsqueda de películas | T2, T4, T5, T10 | Análisis / Diseño / Implementación |
| HU3 – Carrito de compras | T11, T9, T10 | Implementación |
| HU4 – Procesamiento de compras | T12, T11, T9 | Implementación |
| HU5 – Gestión de usuarios (admin) | T9, T7 | Implementación |
| HU6 – Gestión de películas (admin) | T5, T9, T13 | Implementación |
| HU7 – Integración frontend-backend | T14, T9, T10, T11, T12, T13 | Implementación |
| HU8 – Envío automático de correos | T15, T12, T14 | Implementación |
| HU9 – Pruebas de flujo principal | T16, T17, T18, T9–T14 | Pruebas |
| HU10 – Pruebas de usabilidad | T19, T6, T18 | Pruebas / Diseño de interfaces |
| HU11 – Despliegue del sistema | T20, T14, T17 | Despliegue |
| HU12 – Documentación técnica | T21, T4, T5, T14 | Despliegue / Diseño / Implementación |
| HU13 – Manual de usuario | T22, T6, T18 | Despliegue / Diseño / Pruebas |
| HU14 – Integración con IA | T8, T4, T14 | Implementación |
