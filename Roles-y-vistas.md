# Roles y vistas

## Paciente
- Ver y gestionar sus medicamentos.
- Programar recordatorios.
- Ver historial personal y cumplimiento.

## Familiar / Cuidador
- Asociar paciente(s) por correo verificado.
- Agregar/gestionar medicamentos y recordatorios del paciente.
- Ver historial y cumplimiento del paciente.

## Doctor
- Buscar pacientes (con consentimiento/datos mínimos).
- Ver estado general de recordatorios y cumplimiento.
- Generar y registrar **diagnósticos** (texto estructurado).

## Flujo (simplificado)
```mermaid
sequenceDiagram
  participant U as Usuario
  participant A as App Android
  participant F as Firebase Auth
  participant DB as Firestore

  U->>A: Login/Registro
  A->>F: Autenticar
  F-->>A: UID
  A->>DB: Cargar datos por rol
  A-->>U: Navegación a Home según rol
```
