# COPA Vault MVP

Versión inicial local/PWA para probar el concepto.

Incluye bóveda AES-GCM, contraseña maestra derivada con PBKDF2, cuentas, correos, proyectos, URL, contraseña, 2FA, notas, búsqueda y exportación cifrada.

Esta primera versión NO captura credenciales automáticamente desde otras apps. La automatización requiere una extensión Chrome/Edge y, para Android, una integración nativa de Autofill/Credential Manager. Esa parte debe añadirse como siguiente módulo y no debe registrar contraseñas silenciosamente.

Para probar en PC: abre una terminal en esta carpeta y ejecuta:
python -m http.server 8080

Luego visita http://localhost:8080

Para instalar en celular como PWA, publícala bajo HTTPS y usa “Añadir a pantalla de inicio”.
