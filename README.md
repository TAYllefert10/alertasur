# AlertaSur

**Aplicación multiplataforma de reporte y gestión de incidentes de seguridad para pymes.**

AlertaSur permite que cualquier empleado reporte en segundos un correo sospechoso o un incidente de seguridad desde el móvil, y que el responsable de TI los reciba, clasifique, asigne y siga hasta su cierre desde un panel web. En la práctica, es el canal de aviso y la herramienta de trabajo de un pequeño SOC pensado para una empresa pequeña.

> Proyecto Final del módulo **Incidentes en Ciberseguridad** — Curso de Especialización en Ciberseguridad, IES La Marisma.

---

## 🎯 El problema

En una auditoría a una pyme (AgroSur S.L.) se detectó que solo el **11 %** de los correos sospechosos se reportaban, muy lejos del 60 % objetivo. Sin un canal fácil para avisar, los incidentes se descubren tarde, cuando el daño ya está hecho. AlertaSur cierra ese hueco: convierte el aviso en un botón y da a TI la capacidad de detectar y responder a tiempo.

## ✨ Funcionalidades principales (MVP)

- 📱 **Reporte en segundos** de phishing e incidentes desde el móvil (con captura adjunta).
- 🔔 **Notificaciones** al empleado y a TI ante cada cambio de estado.
- 🗂️ **Bandeja de incidentes** para TI con filtros, clasificación y asignación.
- 🔄 **Seguimiento por estados** (nuevo → en curso → resuelto → cerrado) con historial.
- 📊 **Dashboard** con métricas de incidentes y tiempos de respuesta.
- 👥 **Gestión de usuarios y roles** (empleado, TI, dirección).

## 🏗️ Arquitectura

Arquitectura de tres capas: cliente (móvil + web) → API REST → base de datos, con un servicio de notificaciones.

```
┌──────────────┐      HTTPS/REST     ┌──────────────┐        ┌──────────────┐
│  CLIENTE     │ ──────────────────► │   API REST   │ ─────► │   DATOS      │
│  Flutter     │                     │   FastAPI    │        │ PostgreSQL   │
│  (móvil+web) │ ◄─ notificaciones ─ │  (JWT, lógica)│       └──────────────┘
└──────────────┘                     └──────┬───────┘
                                            ▼
                                   Notificaciones (push + correo)
```

## 🧰 Stack tecnológico

| Capa | Tecnología | Motivo |
| --- | --- | --- |
| Frontend (móvil + web) | **Flutter** | Una sola base de código para Android, iOS y web. |
| Backend / API | **FastAPI** (Python) | Ligero, rápido y con documentación OpenAPI automática. |
| Base de datos | **PostgreSQL** | Relacional, robusta y de código abierto. |
| Autenticación | **JWT + bcrypt** | Estándar de la industria; permite añadir MFA. |
| Notificaciones | **Firebase Cloud Messaging + SMTP** | Push multiplataforma y correo de respaldo. |
| Despliegue | **Docker** (VPS / PaaS) | Contenedores reproducibles y de bajo coste. |
| Control de versiones | **Git + GitHub** | Historial de cambios del proyecto. |

## 📁 Estructura del repositorio (prevista)

```
alertasur/
├── docs/            # Documentación del proyecto (DIP, diagramas)
├── backend/         # API FastAPI y modelos de datos
├── frontend/        # Aplicación Flutter (móvil + web)
├── deploy/          # Dockerfiles y configuración de despliegue
└── README.md
```

## 🚀 Puesta en marcha (pendiente de desarrollo)

Las instrucciones de instalación y despliegue se completarán en la fase F6. El objetivo es que un tercero pueda levantar el proyecto siguiendo únicamente este README.

```bash
# Backend (ejemplo previsto)
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# Frontend (ejemplo previsto)
cd frontend
flutter pub get
flutter run
```

## 🗓️ Estado del proyecto

🚧 **En desarrollo — Fase F1 (Kick-Off).** Actualmente se ha entregado el Documento de Inicio de Proyecto (DIP). El desarrollo se planifica a lo largo del curso 2026–2027:

| Fase | Descripción | Periodo |
| --- | --- | --- |
| F1 | Kick-Off y definición de requisitos | Dic 2026 |
| F2 | Diseño de arquitectura y prototipado UI | Ene 2027 |
| F3 | Desarrollo del backend y base de datos | Feb 2027 |
| F4 | Desarrollo del frontend y lógica de negocio | Mar 2027 |
| F5 | Integración, pruebas y corrección | Abr 2027 |
| F6 | Despliegue, documentación y presentación | May 2027 |

## 📄 Documentación

- [`docs/`](docs/) — Documento de Inicio de Proyecto (DIP) y diagramas.

## 🔐 Marco normativo de referencia

RGPD y LOPDGDD, ISO/IEC 27001, Esquema Nacional de Seguridad (ENS, como referencia), taxonomía CCN-CERT y OWASP Top 10.

## 👤 Autor

**José Ángel Aquino Tayllefert** — Analista y desarrollador full-stack.
Módulo *Incidentes en Ciberseguridad* · Profesor: Carlos Basulto Pardo · IES La Marisma.

## 📝 Licencia

Proyecto académico. Uso educativo.
