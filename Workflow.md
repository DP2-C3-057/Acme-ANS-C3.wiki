# Flujo de Trabajo del Equipo

En este proyecto, utilizaremos un tablero de **GitHub Project** con tres columnas:

- **TODO**: Tareas pendientes por comenzar.
- **In Progress**: Tareas en desarrollo.
- **DO**: Tareas finalizadas.

## Tipos de Tareas y Nomenclatura

### 📌 1. Tareas de reuniones
Estas tareas pueden ser asignadas a varias personas.

- **Esquema**: `[REU] <Fecha y hora>`
  - **Ejemplo**: `[REU] 12/02/2025 10:00`

---

### 📌 2. Tareas de requisitos
Estas tareas solo pueden ser asignadas a una persona.

#### 2.1 Individuales

##### 2.1.1 Obligatorias
- **Esquema**: `[REQ-I] Task XX`
  - **Ejemplo**: `[REQ-I] Task 05`
  - XX es el número del requisito en el documento de requisitos individuales.

##### 2.1.2 Opcionales
- **Esquema**: `[REQ-I] Task XX`
  - **Ejemplo**: `[REQ-I] Task 07`
  - XX es el número del requisito en el documento de requisitos individuales.

#### 2.2 Grupales

##### 2.2.1 Obligatorias
- **Esquema**: `[REQ-G] Task XX`
  - **Ejemplo**: `[REQ-G] Task 03`
  - XX es el número del requisito en el documento de requisitos grupales.

##### 2.2.2 Opcionales
- **Esquema**: `[REQ-G] Task XX`
  - **Ejemplo**: `[REQ-G] Task 06`
  - XX es el número del requisito en el documento de requisitos grupales.

#### 2.3 Tareas de Test
Por cada tarea **REQ-I** o **REQ-G** finalizada, se debe crear una tarea de test con la siguiente nomenclatura:

- **Esquema**: `[REQ-I/G] Task XX/TN`
  - **Ejemplo**: `[REQ-I] Task 01/T1` → Primera tarea de test de la Task 01.

#### 2.4 Tareas de Revisión
En caso de modificaciones en una tarea **XX**, se deben crear tareas de revisión con la siguiente nomenclatura:

- **Esquema**: `[REQ-I/G] Task XX/RN`
  - **Ejemplo**: `[REQ-G] Task 02/R1` → Primera revisión de la Task 02.

---

### 📌 3. Tareas específicas de roles

#### 3.1 Organización
Tareas relacionadas con la gestión del equipo y planificación.

- **Esquema**: `[ORG] <Descripción>`
  - **Ejemplo**: `[ORG] Asignación de tareas Sprint 1`

#### 3.2 Revisión de la entrega
Tareas destinadas a revisar una entrega específica.

- **Esquema**: `[REV] Entrega DXX`
  - **Ejemplo**: `[REV] Entrega D02`
  - XX hace referencia al número de la entrega (01, 02, 03, 04).

#### 3.3 Realización de la entrega
Tareas destinadas a la realización y compilación final de la entrega.

- **Esquema**: `[ENT] DXX`
  - **Ejemplo**: `[ENT] D03`
  - XX hace referencia al número de la entrega (01, 02, 03, 04).

---

🔙 [Volver atrás](OnboardingEs)
