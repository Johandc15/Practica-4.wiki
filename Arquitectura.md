# Arquitectura

Este proyecto sigue una arquitectura móvil **nativa Android** con **Kotlin**, usando **Firebase** para autenticación y persistencia (Firestore). Notificaciones locales a través de **AlarmManager** + **BroadcastReceiver**.

## Diagrama (alto nivel)
```mermaid
flowchart LR
  A[App Android (Kotlin)] --> B[Firebase Auth]
  A --> C[Firestore DB]
  A --> D[AlarmManager + BroadcastReceiver]
  C -->|colecciones| E[(usuarios)]
  E --> F[(medicamentos)]
  E --> G[(recordatorios)]
  A --> H[UI por roles]
  H --> H1[Paciente]
  H --> H2[Familiar/Cuidador]
  H --> H3[Doctor]
```

## Módulos clave
- **Auth**: inicio de sesión/registro.
- **Medicamentos**: CRUD por paciente y/o familiar.
- **Recordatorios**: programación de alarmas, notificaciones y acciones.
- **Historial/Estadísticas**: consolidación de tomas y cumplimiento.
- **Vistas por Rol**: navegación y permisos diferenciados.

## Decisiones técnicas
- **Persistencia**: Firestore (colecciones por usuario, subcolecciones por entidad).
- **Sincronización**: listeners o lecturas puntuales; cache local de Firestore si aplica.
- **Notificaciones**: locales; FCM opcional para eventos remotos.
