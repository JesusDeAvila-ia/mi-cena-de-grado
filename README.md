# Mi cena de grado — Publicación

El frontend está configurado para el proyecto Supabase mi-cena-de-grado. La base y sus políticas ya están creadas. Los 54 invitados se cargan automáticamente al crear y confirmar la cuenta de administración con el correo de la organización.

1. Crear un repositorio público dedicado llamado `mi-cena-de-grado`, con README inicial.
2. Subir los archivos descomprimidos a la raíz del repositorio. No subir el ZIP ni los archivos de invitados privados.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > main > /(root) > Save.
4. En Supabase, Authentication > Users > Add user > Create new user. Usar el correo de la organización, una contraseña privada propia y confirmar ese correo en la creación.
5. Abrir la dirección que muestra GitHub Pages e iniciar sesión. Verificar que aparecen 54 personas y 3 confirmadas.

No requiere Google Sheets. No contiene contraseñas ni datos personales de invitados. La clave pública de Supabase está diseñada para el frontend; la base aplica RLS. No se ha verificado todavía el despliegue ni una sesión real de usuario.
