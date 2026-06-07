# Sales Prompt System — SaaS

> Sistema de 4 prompts interconectados para cerrar más clientes, retenerlos y escalar el proceso de ventas SaaS sin perder tiempo redactando desde cero.

---

## El problema que resuelve

Cada semana, los equipos de ventas pierden horas pensando cómo escribir el primer mensaje, cómo estructurar un diagnóstico, qué decir en el cierre, o cómo hacer seguimiento sin sonar insistente.

Este sistema convierte esas horas en minutos. No es un prompt suelto — es un flujo documentado donde el output de cada prompt alimenta el siguiente.

---

## Flujo del sistema

```
┌─────────────────────────────┐
│  PROMPT 1                   │
│  Análisis de prospecto      │  ← nuevo prospecto identificado
│  + primer contacto          │
└─────────────┬───────────────┘
              │ perfil + señales de dolor
              ▼
┌─────────────────────────────┐
│  PROMPT 2                   │
│  Diagnóstico gratuito       │  ← prospecto respondió
│  personalizado              │
└─────────────┬───────────────┘
              │ documento de diagnóstico
              ▼
┌─────────────────────────────┐
│  PROMPT 3                   │
│  Propuesta comercial        │  ← prospecto interesado
│  + script de cierre         │
└─────────────┬───────────────┘
              │ cliente cerrado
              ▼
┌─────────────────────────────┐
│  PROMPT 4                   │
│  Retención + upsell         │  ← cada 30 días
│  + rescate de churn         │
└─────────────────────────────┘
```

---

## Prompts del sistema

### Prompt 1 — Analizador de prospecto + primer contacto

**Cuándo usarlo:** Al identificar un prospecto nuevo en LinkedIn, Instagram o por referido.

**Input:** Nombre, empresa, industria, observación, problema detectado.

**Output:**
- Perfil rápido del prospecto (5 puntos)
- Señales de dolor identificadas
- Ángulo de entrada recomendado
- 3 mensajes listos para copiar: LinkedIn · Email · WhatsApp

→ [Ver prompt completo](prompts/01-analizador-prospecto.md)

---

### Prompt 2 — Diagnóstico gratuito personalizado

**Cuándo usarlo:** Cuando el prospecto responde al primer contacto.

**Input:** Output del Prompt 1 + respuestas del prospecto + herramientas que usa + métricas mencionadas.

**Output:**
- Diagnóstico de 5 secciones (situación, problemas, benchmark, oportunidad, próximos pasos)
- Tono de consultor independiente, no de vendedor
- Listo para compartir como documento o presentación

→ [Ver prompt completo](prompts/02-diagnostico-gratuito.md)

---

### Prompt 3 — Propuesta comercial + script de cierre

**Cuándo usarlo:** El prospecto reacciona positivamente al diagnóstico.

**Input:** Output del Prompt 2 + reacción del prospecto + objeción principal + señales de urgencia/presupuesto.

**Output:**
- Propuesta personalizada con ROI estimado y plan de implementación
- Script de reunión de cierre (20 minutos, paso a paso)
- Respuestas listas para las 3 objeciones más comunes
- Email de seguimiento post-reunión

→ [Ver prompt completo](prompts/03-propuesta-cierre.md)

---

### Prompt 4 — Retención + upsell + rescate de churn

**Cuándo usarlo:** Cliente cerrado. Se repite cada 30 días.

**Input:** Nombre, plan contratado, tiempo como cliente, último contacto, señales de uso.

**Output:**
- Health check del cliente
- Secuencia de 4 semanas con mensajes listos
- Mensaje de upsell (si aplica)
- Mensaje de rescate si hay señales de churn

→ [Ver prompt completo](prompts/04-retencion-upsell.md)

---

## Ejemplo completo

Ver [`examples/caso-completo-carlos-mendez.md`](examples/caso-completo-carlos-mendez.md) para un walkthrough de los 4 prompts con un prospecto ficticio de logística.

---

## Cómo usarlo con Claude Code

Este repositorio incluye un archivo `CLAUDE.md` que le da contexto a Claude Code sobre cómo ejecutar el sistema.

```bash
# Clonar el repositorio
git clone git@github.com:Darkcode2218/Project_prompt_sales_platzi.git
cd Project_prompt_sales_platzi

# Abrir con Claude Code
claude .
```

Luego puedes decirle a Claude Code:

```
"Corre el prompt 1 para María García de TechCorp"
"Genera el diagnóstico para el prospecto de ayer"
"¿En qué etapa está Logística Ágil?"
"Prepara el plan de retención para el cliente XYZ"
```

Claude Code leerá los prompts, te pedirá las variables, ejecutará el flujo y guardará los outputs en `prospects/{empresa}/`.

---

## Estructura del repositorio

```
sales-prompt-system/
├── CLAUDE.md                          ← instrucciones para Claude Code
├── README.md                          ← este archivo
├── prompts/
│   ├── 01-analizador-prospecto.md
│   ├── 02-diagnostico-gratuito.md
│   ├── 03-propuesta-cierre.md
│   └── 04-retencion-upsell.md
├── examples/
│   └── caso-completo-carlos-mendez.md
├── docs/
│   ├── flujo-sistema.md
│   └── guia-equipo.md
└── prospects/
    └── templates/
        └── nuevo-prospecto.md
```

---

## Para el equipo

Cualquier persona del equipo puede usar este sistema. Solo necesita:

1. Abrir el prompt correspondiente a la etapa del prospecto
2. Rellenar las variables en `[CORCHETES]`
3. Pegar el prompt en Claude, ChatGPT, Gemini o Copilot
4. Revisar el output antes de enviarlo

El sistema está diseñado para equipos de 2 a 5 personas. No requiere conocimientos técnicos.

---

## Canales soportados

- LinkedIn
- Email
- WhatsApp

---

## Resultado concreto

Ahorro estimado por prospecto: **45–60 minutos** de redacción y análisis.  
Con 10 prospectos por semana: **7–10 horas ahorradas semanalmente** por persona del equipo.

---

## Proyecto

Desarrollado como parte del reto de productividad con IA — Platzi.  
Proyecto 1 de 5: Sistema de prompts para ventas SaaS.
