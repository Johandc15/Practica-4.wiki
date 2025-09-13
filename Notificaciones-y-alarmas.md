# Notificaciones y alarmas

## Conceptos
- **AlarmManager**: programa disparos en hora exacta.
- **BroadcastReceiver**: recibe el disparo y muestra notificación.
- **Acciones**: botones como **Tomar** o **Posponer** que actualizan estado o reprograman.

## Flujo
```mermaid
flowchart TD
  A[Usuario configura recordatorio] --> B[Programar alarma (hora)]
  B --> C[BroadcastReceiver al disparar]
  C --> D[Mostrar notificación con acciones]
  D -->|Tomar| E[Actualizar estado en Firestore]
  D -->|Posponer| F[Reprogramar +10 min]
```

## Buenas prácticas
- Crear canal de notificación (Android 8+).
- Usar `setExactAndAllowWhileIdle` para alarmas puntuales.
- Manejar permisos de notificación (Android 13+).
