# Seguridad y privacidad

- **Autenticación** con Firebase Auth (correo/contraseña).
- Reglas **Firestore** basadas en `request.auth.uid`.
- **Mínimos datos personales** y consentimiento explícito al asociar pacientes.
- Cifrado en tránsito (HTTPS). Evitar almacenar datos sensibles en texto plano.
- Limpieza de credenciales en logs. Revisión de permisos solicitados en AndroidManifest.
