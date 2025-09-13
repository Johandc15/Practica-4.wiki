# Modelo de datos (Firestore)

> **Nota**: Ajusta los nombres exactos de colecciones/campos según tu implementación.

## Estructura propuesta
```
usuarios/{uid}
  nombre, apellido, correo, usuario, tipoUsuario
  medicamentos/{medId}
    nombre, dosis, cantidad, horario, notas
  recordatorios/{recId}
    medicamentoId, nombreMedicamento, hora, repeticiones, tomado, fechaRegistro

familiares/{fid}
  pacientesAsociados/{pacienteUid}
    nombre, correo
```

## Consideraciones
- Normaliza campos críticos (por ejemplo, correos en minúsculas).
- Usa **UID** del auth como `documentId` de `usuarios` para alineación segura.
- Índices compuestos: crear si haces consultas por múltiples campos.
