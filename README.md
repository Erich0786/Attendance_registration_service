Employee Attendance Registration System / Sistema de Asistencia 🇨🇱

A functional desktop application built with Python and Tkinter designed to automate employee attendance logging and time-tracking calculations for industrial operations, integrating a relational MySQL database.

Features / Características

* Real-time Logging:** Automates the clock-in, lunch break out, lunch break in, and clock-out event registration.
* Business Logic Automation:** Implements automated calculations for total hours worked and shift delay tracking (grace period assessment against formal schedules).
* Relational Database Integration:** Direct connection to MySQL executing dynamic data queries and data updates securely.
* User-Friendly GUI:** Simple, lightweight, and accessible administrative interface designed with Tkinter.

---

Tech Stack / Tecnologías Utilizadas

* Language: Python 3.x
* GUI Framework: Tkinter
* Database: MySQL (Relational Model)
* Driver: `mysql-connector-python`

---

Database Schema / Estructura del Modelo Relacional

The architecture handles core operations through two primary relational tables:

1. `empleados`**: Stores core worker metadata (`id_empleado`, `rut`, `nombre_completo`).
2. `registro_asistencia`**: Manages operational datetime logs for each shift, linking back via Foreign Keys (`id_empleado_fk`, `fecha`, `ingreso`, `salida_colacion`, `regreso_colacion`, `egreso`, `atraso_minutos`).

---

Installation & Setup / Instalación

1. Clone this repository / Clonar el repositorio:**
```bash
   git clone [https://github.com/Erich0786/tu-repositorio.git](https://github.com/Erich0786/Attendance_registration_service.git)