# Evaluación de seguridad y remediación

Evaluador: Víctor Cornejo. Fecha: 27/11/2026. Grupo 13, SystemBomb. Calificación: 16/20. Alcance: repositorio original omar01718/SystemBombV3 y laboratorio evaluado.

| Hallazgo | Clasificación | Severidad | Estado |
| --- | --- | --- | --- |
| H01: cuentas de demostración fijas y compartidas | OWASP A07:2021; CWE-1392 / CWE-798 | CVSS 3.1: 6.8 (media) | Remediación operativa pendiente |

El docente verificó RLS y el acceso limitado al perfil propio del bombero. Los controles del código base incluyen Supabase Auth, políticas RLS, restricciones de base de datos, consultas estructuradas, funciones transaccionales, auditoría y cabeceras de seguridad. No constituyen garantía absoluta contra vulnerabilidades.

## Acciones correctivas

1. No publicar contraseñas en la documentación.
2. Rotar o desactivar las cuentas compartidas en Supabase y revocar sesiones cuando corresponda.
3. Proporcionar cuentas individuales temporales mediante un canal privado.
4. Verificar en un entorno autorizado el rechazo de las credenciales anteriores y el cumplimiento de los permisos por rol.
5. Registrar fecha, responsable y evidencia sin divulgar secretos.

La documentación de este repositorio no contiene las contraseñas de demostración. No se ha modificado Supabase ni se ha verificado la remediación en Vercel.

Referencia: Cornejo, V. (2026, 27 de noviembre). Informe técnico de seguridad: Evaluación de penetración, Grupo 13. Universidad Continental.
