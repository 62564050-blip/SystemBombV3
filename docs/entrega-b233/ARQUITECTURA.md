# Arquitectura

```mermaid
flowchart LR
 U[Usuario] --> V[Next.js y React]
 V --> C[SupabaseAppContext]
 C --> A[Supabase Auth]
 C --> R[Repositorios]
 R --> D[(PostgreSQL)]
 A --> D
 D --> P[RLS y restricciones]
 D --> T[Transacciones y auditoría]
```

Separación modular; no existe API propia MVC clásica.
