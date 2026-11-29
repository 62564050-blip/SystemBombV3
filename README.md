# SystemBomb V3

Sistema web de gestión de recursos y trazabilidad operativa de la Compañía de Bomberos Virgen de Chapi N.° 233, Paucarpata, Arequipa.

Universidad Continental — Programación Web. Grupo 13.

- Aplicación: https://system-bomb-v3.vercel.app/
- Código base y atribución: https://github.com/omar01718/SystemBombV3
- [Evaluación de seguridad](SEGURIDAD_OWASP.md)
- [Guía de configuración](supabase/GUIA_CONFIGURACION.md)
- [Despliegue](supabase/DESPLIEGUE_VERCEL.md)
- [Guía de entrega](docs/entrega-b233/Guia-del-docente.md)

## Arquitectura y funcionalidades

Next.js, React, TypeScript, Tailwind CSS y Supabase (PostgreSQL, Auth y RLS). Las vistas están en src/components; SupabaseAppContext coordina el estado de la interfaz; los repositorios de src/lib acceden a datos y las migraciones establecen las restricciones y permisos. Es una arquitectura modular, no MVC clásico estricto.

Inventario, préstamos, devoluciones, anulación administrativa, mantenimiento, alertas, auditoría y roles de administrador de logística y bombero operativo.

## Instalación

1. Ejecutar npm ci con Node.js compatible.
2. Copiar .env.example a .env.local y configurar un proyecto Supabase autorizado.
3. Revisar y aplicar migraciones 001 a 008 en orden.
4. Crear usuarios individuales y perfiles autorizados.
5. Ejecutar npm run dev.
6. Ejecutar npm run lint y npm run build antes de publicar.

## Seguridad

Evaluación docente del 27/11/2026: 16/20. RLS verificada en el laboratorio original. H01: credenciales de demostración fijas y compartidas (CVSS 6.8). No se publican las contraseñas en este repositorio. La rotación o desactivación de cuentas en Supabase y la verificación posterior siguen pendientes.

No publicar datos personales, entrevistas ni secretos. El despliegue existente no se ha cambiado al importar este repositorio. No se declara una licencia propia sin acuerdo de los autores; conservar atribuciones y licencias de terceros.
