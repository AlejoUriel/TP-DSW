# Propuesta TP DSW

## Grupo

### Integrantes

- 53796 - Alodi, Milton (com 301)
- 54483 - Borda, Iael (com 301)
- 54449 - Martinez, Ramiro (com 301)
- 52665 - Mistraletti, Alejo (com 303)

### Repositorios y Seguimiento

- **Backend**: [AlejoMistra/Back-TP-DSW](https://github.com/AlejoMistra/Back-TP-DSW) · [Pull Requests](https://github.com/AlejoMistra/Back-TP-DSW/pulls) · [Issues](https://github.com/AlejoMistra/Back-TP-DSW/issues) · [Documentación (`docs/`)](https://github.com/AlejoMistra/Back-TP-DSW/tree/main/docs)
- **Frontend**: [AlejoMistra/Front-TP-DSW](https://github.com/AlejoMistra/Front-TP-DSW) · [Pull Requests](https://github.com/AlejoMistra/Front-TP-DSW/pulls) · [Issues](https://github.com/AlejoMistra/Front-TP-DSW/issues) · [Documentación (`docs/`)](https://github.com/AlejoMistra/Front-TP-DSW/tree/main/docs)
- **Minutas de reunión**: [`minutas_reunion.md`](./minutas_reunion.md)
- **Despliegue Frontend (Vercel)**: [https://tp-dsw-front.vercel.app](https://tp-dsw-front.vercel.app)
- **Despliegue Backend (Render)**: [https://back-tp-dsw-whzb.onrender.com](https://back-tp-dsw-whzb.onrender.com) (`GET /health`)

## Tema

Sistema de gestión para gimnasio (**MyGymManager**).

### Descripción

Sistema de gestión para un gimnasio que permite administrar usuarios, socios, membresías, pagos, clases e instructores.
Los instructores crean ejercicios y rutinas de entrenamiento parametrizadas, y dictan sesiones de clases.
Los socios pueden consultar el estado de su membresía, revisar su historial de pagos o renovar su cuota online mediante Mercado Pago, explorar rutinas para su entrenamiento diario y reservar o cancelar cupos en las clases grupales disponibles.
El personal administrativo gestiona altas de socios, planes de membresía, instructores, pagos presenciales, envío de recordatorios de vencimiento por correo electrónico y programación de clases individuales o recurrentes.

### Diagrama de clases (Modelo de datos final)

El siguiente diagrama refleja el modelo de datos implementado en Prisma (`Back-TP-DSW/prisma/schema.prisma`). Todas las entidades incorporan campos de auditoría y borrado lógico (`createdAt`, `updatedAt`, `deletedAt`).

```mermaid
classDiagram

class User {
  +int id
  +string email
  +string? passwordHash
  +AccountStatus accountStatus
  +UserRole role
  +boolean isActive
  +int failedLoginAttempts
  +DateTime? lockedUntil
  +DateTime? lastLoginAt
}

class Member {
  +int id
  +string name
  +string surname
  +string? phone
  +docType docType
  +string docNumber
  +DateTime birthDate
  +Status status
  +int userId
}

class Instructor {
  +int id
  +string name
  +string surname
  +string? phone
  +docType docType
  +string docNumber
  +DateTime joinDate
  +int userId
}

class MembershipPlan {
  +int id
  +string name
  +string? description
  +float price
  +int durationDays
}

class Membership {
  +int id
  +DateTime startDate
  +DateTime endDate
  +MembershipStatus status
  +DateTime? lastExpirationNoticeSentAt
  +int memberId
  +int membershipPlanId
}

class Payment {
  +int id
  +Decimal amount
  +PaymentMethod method
  +PaymentStatus status
  +string? externalReference
  +string? gatewayOrderId
  +string? gatewayPaymentId
  +DateTime paymentDate
  +DateTime periodStart
  +DateTime periodEnd
  +int membershipId
}

class ClassSchedule {
  +int id
  +string name
  +string? description
  +ClassCategory category
  +int maxCapacity
  +int durationMinutes
}

class ClassSession {
  +int id
  +int classScheduleId
  +int? instructorId
  +int? recurrenceId
  +DateTime date
  +string startTime
  +int remainingCapacity
  +ClassStatus status
}

class ClassSessionRecurrence {
  +int id
  +string? daysOfWeek
  +DateTime startDate
  +DateTime endDate
}

class ClassBooking {
  +int id
  +int memberId
  +int classSessionId
  +DateTime bookingDate
  +ClassBookingStatus status
}

class Exercise {
  +int id
  +string name
  +string? description
  +string muscleGroup
  +DifficultyLevelExercise difficultyLevel
}

class Routine {
  +int id
  +string name
  +string? description
  +DifficultyLevelExercise difficulty
  +int instructorId
}

class RoutineExercise {
  +int id
  +int routineId
  +int exerciseId
  +int? order
  +int? reps
  +int? sets
  +float? weight
  +string? notes
}

%% RELATIONSHIPS

User "1" --> "0..1" Member : profile
User "1" --> "0..1" Instructor : profile

Member "1" --> "0..1" Membership : has
Membership "0..*" --> "1" MembershipPlan : corresponds to
Membership "1" --> "0..*" Payment : records

Member "1" --> "0..*" ClassBooking : makes
ClassSession "1" --> "0..*" ClassBooking : has

ClassSchedule "1" --> "0..*" ClassSession : generates
Instructor "0..1" --> "0..*" ClassSession : teaches
ClassSessionRecurrence "0..1" --> "0..*" ClassSession : groups

Instructor "1" --> "0..*" Routine : creates
Routine "1" --> "0..*" RoutineExercise : contains
Exercise "1" --> "0..*" RoutineExercise : appears in
```

#### Principales ajustes respecto del modelo inicial

- **Autenticación y roles (`User`)**: se extrajo la identidad de acceso (`email`, `passwordHash`, `role`, `accountStatus`, bloqueo por intentos fallidos) a la entidad `User`, vinculada `1:1` con `Member` o `Instructor`.
- **Historial de pagos (`Payment`)**: se reemplazaron los campos `lastPaymentMethod` y `lastAmountPaid` de `Membership` por la entidad `Payment` (`1:N` desde `Membership`), soportando tanto cobros presenciales como pagos online con Mercado Pago (`externalReference`, `gatewayOrderId`, `gatewayPaymentId`, `status`).
- **Instructores en sesiones**: la relación del instructor se asoció a `ClassSession` (en lugar de `ClassSchedule`) para permitir distintos instructores según fecha y horario.
- **Recurrencia simplificada**: `ClassSessionRecurrence` almacena `daysOfWeek`, `startDate` y `endDate` (se eliminó `frequency` al modelar recurrencia semanal por días de la semana).
- **Datos de documento y avisos**: `Member` e `Instructor` incorporaron `docType` y `docNumber`; `Membership` incorporó `lastExpirationNoticeSentAt` para el envío de recordatorios de vencimiento; `RoutineExercise` incorporó `weight`.

## Alcance Funcional

### Alcance Mínimo

Regularidad:

| Req               | Detalle                                                                                                                                                                                                                                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| CRUD simple       | 1. CRUD Socio<br>2. CRUD Plan de Membresía<br>3. CRUD Instructor<br>4. CRUD Ejercicio                                                                                                                                                                                                                                          |
| CRUD dependiente  | 1. CRUD Membresía {depende de} CRUD Socio y CRUD Plan de Membresía<br>2. CRUD Rutina {depende de} CRUD Instructor y CRUD Ejercicio                                                                                                                                                                                             |
| Listado + detalle | 1. Listado de socios filtrado por estado de membresía (activo/vencido) y/o nombre, muestra nombre, DNI y estado => detalle muestra datos del socio y membresía vigente<br>2. Listado de Rutinas filtrado por nivel => detalle muestra datos completos de los ejercicios                                                        |
| CUU/Epic          | 1. Registrar nuevo socio y asignarle un plan de membresía<br>2. Reserva y cancelación de cupo en clases por parte del socio: el socio consulta sesiones disponibles y reserva su cupo; el sistema valida disponibilidad y descuenta el cupo en tiempo real. El socio puede además cancelar su reserva restituyendo la vacante. |

Adicionales para Aprobación:

| Req      | Detalle                                                                                                                                                                                                                                                                                                                                               |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CRUD     | 1. CRUD Socio<br>2. CRUD Plan de Membresía<br>3. CRUD Instructor<br>4. CRUD Ejercicio<br>5. CRUD Horario y Sesión de Clase {depende de} CRUD Instructor<br>6. CRUD Membresía {depende de} CRUD Socio y CRUD Plan de Membresía<br>7. CRUD Rutina {depende de} CRUD Instructor y CRUD Ejercicio                                                         |
| CUU/Epic | 1. Registrar nuevo socio y asignarle un plan de membresía<br>2. Reserva y cancelación de cupo en clases por parte del socio con control de cupo en tiempo real<br>3. Crear y gestionar rutinas de catálogo con ejercicios parametrizados por parte del instructor<br>4. Registrar pago de membresía y renovar automáticamente la fecha de vencimiento |

### Alcance Adicional Voluntario

| Req      | Detalle                                                                                                                                                                                |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Listados | 1. Listado de actividades del día, muestra horarios, descripción, instructores, socios inscriptos y cupo restante<br>2. Socios con membresía próxima a vencer (en los próximos 7 días) |
| Otros    | 1. Integración con pasarela de pago externa (Mercado Pago — Checkout Pro + Webhooks)<br>2. Envío de recordatorios de vencimiento de membresía por correo electrónico (Nodemailer SMTP) |
