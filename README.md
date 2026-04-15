# Keret Kinesiología — Turnero Online

Sistema de agenda web para consultorio kinésico.
Stack: **Next.js 14** · **Supabase** · **Vercel**

---

## Estructura del proyecto

```
src/
  app/
    page.tsx                  ← Reserva de turno (público)
    layout.tsx                ← Layout raíz + nav
    globals.css               ← Design system completo
    admin/
      page.tsx                ← Panel admin (agenda, pacientes, bloqueos)
      login/page.tsx          ← Login admin
    api/
      slots/route.ts          ← GET slots disponibles por fecha
      appointments/
        route.ts              ← GET lista / POST reserva
        [id]/route.ts         ← PATCH estado/notas / DELETE
        expire/route.ts       ← POST expirar turnos (cron)
      patients/route.ts       ← GET lista pacientes
      blocks/route.ts         ← GET/POST/DELETE bloqueos
      admin/login/route.ts    ← POST login admin
  hooks/index.ts              ← Hooks de data fetching
  lib/
    supabase.ts               ← Clientes Supabase (anon + service)
    business.ts               ← Lógica de negocio pura
  types/index.ts              ← Tipos TypeScript
  middleware.ts               ← Protección rutas /admin
supabase/migrations/
  001_initial.sql             ← Schema completo
  002_helpers.sql             ← RPCs, vistas, índices
vercel.json                   ← Cron job expiración (cada minuto)
```

---

## Setup en 5 pasos

### 1. Crear proyecto en Supabase

1. Ir a [supabase.com](https://supabase.com) → New Project
2. Copiar los valores de Settings → API:
   - `Project URL`
   - `anon public` key
   - `service_role` key

### 2. Ejecutar migraciones

En el SQL Editor de Supabase, ejecutar en orden:

```sql
-- Pegar contenido de supabase/migrations/001_initial.sql
-- Luego pegar contenido de supabase/migrations/002_helpers.sql
```

### 3. Configurar variables de entorno

```bash
cp .env.example .env.local
```

Editar `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://XXXXXXXXXX.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGci...
CRON_SECRET=genera_con_openssl_rand_hex_32
ADMIN_PASSWORD=tu_password_admin
```

### 4. Instalar y correr en local

```bash
npm install
npm run dev
```

- Turnero paciente: http://localhost:3000
- Panel admin: http://localhost:3000/admin

### 5. Deploy en Vercel

```bash
npx vercel
```

O conectar el repositorio desde [vercel.com](https://vercel.com).

Agregar las mismas variables de entorno en Vercel → Settings → Environment Variables.

El cron de expiración (`vercel.json`) se activa automáticamente en deploy.

---

## Configuración del negocio

Todos los parámetros se modifican directamente en la tabla `config` de Supabase:

| Key | Valor default | Descripción |
|-----|---------------|-------------|
| `slot_duration_mins` | 60 | Duración de cada turno |
| `retention_mins` | 60 | Tiempo de retención pendiente seña |
| `sena_pct` | 50 | % del valor como seña |
| `consult_price` | 8000 | Precio de consulta (ARS) |
| `block_threshold` | 2 | Eventos para bloquear paciente |
| `whatsapp_number` | 542974000000 | Número WhatsApp (sin +) |
| `alias_transferencia` | KERET.KINESIOLOGIA | Alias CBU/CVU |

Para cambiar horarios: modificar tabla `working_hours` (dow = día de semana, 1=Lun…5=Vie).

---

## Flujo de reserva

```
Paciente selecciona fecha/slot
  → POST /api/appointments  (estado: pendiente_sena, expires_at = now + 60min)
  → Paciente transfiere seña y envía comprobante por WhatsApp
  → Admin confirma: PATCH /api/appointments/:id { sena_recibida: true }
  → Estado → confirmado

Si no confirma en 60min:
  → Vercel Cron → POST /api/appointments/expire
  → Estado → expirado, slot liberado
```

## Estados de turno

```
pendiente_sena → confirmado
pendiente_sena → expirado    (automático por cron)
confirmado     → completado
confirmado     → cancelado
confirmado     → no_show
confirmado     → reprogramado
```

## Bloqueo automático de pacientes

Cuando `cancelaciones + reprogramaciones >= block_threshold` (default: 2):
- Se activa `patients.blocked = true`
- Se bloquea la reserva online con mensaje de contacto directo

---

## Próximos pasos sugeridos

- [ ] Recordatorios automáticos 48/24hs (Twilio WhatsApp Business API)
- [ ] Autenticación admin con Supabase Auth (reemplazar cookie simple)
- [ ] Vista semanal en agenda admin
- [ ] Exportar agenda a PDF/Excel
- [ ] Feedback post-consulta automático
