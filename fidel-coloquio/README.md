# I Coloquio Internacional: Fidel legado y visión
## Plataforma de Registro Online

### Stack Tecnológico
- **Frontend**: HTML5 + CSS3 + Vanilla JS (ES6 Modules)
- **Backend/BD/Auth**: Supabase (PostgreSQL + Auth + Realtime + Edge Functions)
- **Hosting**: Netlify (Static + Functions)
- **Deploy**: Automático desde GitHub

### URLs de Producción
| Función | URL |
|---------|-----|
| Landing / Selector región | `https://<proyecto>.netlify.app/` |
| Formulario Latinoamérica | `https://<proyecto>.netlify.app/forms/form.html?r=LAC` |
| Formulario Norteamérica | `https://<proyecto>.netlify.app/forms/form.html?r=NAM` |
| Formulario Europa | `https://<proyecto>.netlify.app/forms/form.html?r=EUR` |
| Formulario Asia/Oceanía | `https://<proyecto>.netlify.app/forms/form.html?r=ASI` |
| Formulario África/Medio Oriente | `https://<proyecto>.netlify.app/forms/form.html?r=AFR` |
| Panel Admin Login | `https://<proyecto>.netlify.app/admin/login.html` |
| Admin - Inscripciones (CRUD) | `https://<proyecto>.netlify.app/admin/tabla-inscripciones.html` |
| Admin - Estadísticas | `https://<proyecto>.netlify.app/admin/estadisticas.html` |
| Admin - Exportar | `https://<proyecto>.netlify.app/admin/export.html` |
| CSV Público (Power Query) | `https://<proyecto>.netlify.app/api/export?format=csv` |

### Credenciales Admin
| Usuario | Email | Contraseña | Rol |
|---------|-------|------------|-----|
| agencia | agencia@coloquio.cu | agencia | admin |
| funcionario | funcionario@coloquio.cu | funcionario | admin |

### Estructura del Proyecto
```
fidel-coloquio/
├── index.html                 # Landing / selector de región
├── forms/
│   ├── form.html              # Formulario único (region via ?r=LAC)
│   ├── success.html           # Confirmación + folio
│   └── error.html             # Error genérico
├── admin/
│   ├── login.html             # Login Supabase Auth
│   ├── dashboard.html         # Panel principal con tabs
│   ├── tabla-inscripciones.html # Grid editable CRUD
│   ├── estadisticas.html      # Dashboard KPIs + drill-down
│   └── export.html            # Exportar Excel/CSV
├── assets/
│   ├── css/
│   │   ├── variables.css      # Colores, spacing, tipografía
│   │   ├── base.css           # Reset, tipografía, utilidades
│   │   ├── form.css           # Estilos formulario
│   │   ├── admin.css          # Estilos panel admin
│   │   └── print.css          # Para imprimir credenciales
│   ├── js/
│   │   ├── supabase-client.js # Cliente Supabase configurado
│   │   ├── auth.js            # Login/logout/session admin
│   │   ├── form-logic.js      # Validación, envío, folio
│   │   ├── admin-table.js     # Grid editable (Tabulator)
│   │   ├── stats.js           # Gráficos (Chart.js) + tablas
│   │   ├── export.js          # SheetJS export
│   │   └── utils.js           # Helpers (fecha, edad, validación)
│   └── images/
│       └── logo.svg
├── netlify/
│   └── functions/
│       └── export-csv.js      # CSV público para Power Query
├── supabase/
│   ├── schema.sql             # SQL completo
│   ├── seed-paises.sql        # INSERT países
│   ├── seed-regiones.sql      # INSERT regiones
│   └── policies.sql           # RLS policies
└── netlify.toml
```

### Desarrollo Local
```bash
npm install
netlify dev
```

### Despliegue
1. Push a GitHub
2. Conectar repo en Netlify
3. Configurar variables de entorno
4. Deploy automático