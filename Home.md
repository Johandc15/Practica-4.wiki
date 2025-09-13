# Recordatorios de Medicación — Wiki del Proyecto

> **Estado**: en construcción · **Última actualización**: 2025-09-13

Bienvenido/a a la wiki del proyecto de **recordatorios de medicación** para Android. Esta wiki está escrita en **Markdown** y organizada para que cualquier integrante del equipo pueda **instalar, entender, contribuir** y **dar soporte** al sistema.

## Navegación rápida
- [[Arquitectura]]
- [[Instalación y configuración]]
- [[Características]]
- [[Roles y vistas]]
- [[Modelo de datos (Firestore)]]
- [[Notificaciones y alarmas]]
- [[Seguridad y privacidad]]
- [[Pruebas y calidad]]
- [[Cronograma]]
- [[Roadmap]]
- [[Changelog]]
- [[FAQ]]
- [[Troubleshooting]]
- [[Contribuir]]
- [[Licencia]]

---

## Resumen del proyecto
Aplicación móvil Android para **mejorar la adherencia a la medicación** de pacientes, con soporte para **tres roles** (Paciente, Familiar/Cuidador y Doctor), registro y autenticación, gestión de medicamentos y **recordatorios con notificaciones**.

### Objetivos
- Aumentar la adherencia al tratamiento mediante recordatorios y seguimiento.
- Facilitar la **gestión de medicamentos** por parte de pacientes y familiares/cuidadores.
- Proveer a doctores de **estadísticas** y **vista general** del cumplimiento.

### Alcance
- App Android (Kotlin) + Backend-as-a-Service con Firebase (Auth, Firestore, Cloud Messaging opcional).
- Notificaciones locales (AlarmManager/BroadcastReceiver) y acciones para **Tomar** / **Posponer**.
- Módulos por rol, vistas y flujo de navegación específico.
