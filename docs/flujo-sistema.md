# Flujo del sistema — Cómo se conectan los 4 prompts

## Diagrama de flujo

```
ENTRADA: Nuevo prospecto identificado
         (LinkedIn, Instagram, Email, referido)
              │
              ▼
┌─────────────────────────────────────────────────┐
│  PROMPT 1 — Analizador de prospecto             │
│                                                 │
│  Input:  nombre, empresa, industria,            │
│          observación, problema detectado        │
│                                                 │
│  Output: perfil rápido (5 puntos)               │
│          señales de dolor (3)                   │
│          ángulo de entrada                      │
│          mensajes × 3 canales                  │
└────────────────────┬────────────────────────────┘
                     │
          [PROSPECTO RESPONDE]
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  PROMPT 2 — Diagnóstico gratuito                │
│                                                 │
│  Input:  output P1 + respuestas del prospecto   │
│          + herramientas actuales + métricas     │
│                                                 │
│  Output: diagnóstico de 5 secciones             │
│          situación · problemas · benchmark      │
│          oportunidad · próximos pasos           │
└────────────────────┬────────────────────────────┘
                     │
          [PROSPECTO PIDE PROPUESTA]
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  PROMPT 3 — Propuesta + script de cierre        │
│                                                 │
│  Input:  output P2 + reacción del prospecto     │
│          + objeción principal + señales         │
│                                                 │
│  Output: propuesta personalizada con ROI        │
│          script de reunión de 20 minutos        │
│          manejo de 3 objeciones                 │
│          email post-reunión                     │
└────────────────────┬────────────────────────────┘
                     │
             [CLIENTE CERRADO]
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│  PROMPT 4 — Retención + upsell + churn rescue   │
│                                                 │
│  Input:  nombre, plan, tiempo, último contacto, │
│          señales de uso                         │
│                                                 │
│  Output: health check (Verde/Amarillo/Rojo)     │
│          secuencia de 4 semanas                 │
│          mensaje de upsell (si aplica)          │
│          mensaje de rescate (si aplica)         │
│                                                 │
│  Se repite cada 30 días ↺                       │
└─────────────────────────────────────────────────┘
```

---

## Qué se transfiere entre prompts

### De Prompt 1 → Prompt 2

El Prompt 2 recibe directamente:
- El **Perfil Rápido** (5 puntos) generado en el P1
- Las **Señales de Dolor** (3 señales con explicación)

Esto hace que el diagnóstico ya tenga la base analítica del prospecto, sin tener que repetir la investigación.

### De Prompt 2 → Prompt 3

El Prompt 3 recibe:
- El **diagnóstico completo** (las 5 secciones)
- El contexto de la reacción del prospecto al diagnóstico

Esto permite que la propuesta conecte exactamente con el lenguaje y los problemas que el prospecto ya reconoció, no con una propuesta genérica.

### De Prompt 3 → Prompt 4

El Prompt 4 no usa directamente el output del Prompt 3, pero parte del mismo prospecto que ya es cliente. La carpeta `prospects/{empresa}/` mantiene todo el historial accesible.

---

## Puntos de decisión en el flujo

El flujo no es lineal en todos los casos. Hay puntos donde el proceso puede detenerse o bifurcarse:

### Después del Prompt 1
- **El prospecto responde** → continúa al Prompt 2
- **El prospecto no responde en 5 días** → segundo intento con otro canal
- **El prospecto dice que no le interesa** → fuera del flujo por ahora

### Después del Prompt 2
- **El prospecto quiere continuar** → Prompt 3
- **El prospecto pide tiempo** → seguimiento en 2 semanas con nuevo contexto
- **El prospecto no era el decisor real** → repetir P2 incluyendo al decisor

### Después del Prompt 3
- **El cliente cierra** → Prompt 4
- **El cliente necesita aprobación** → apoyo con material para el decisor
- **El cliente no cierra en este ciclo** → marcarlo para reactivación en 60–90 días

---

## Tiempo total por ciclo

| Etapa | Tiempo de setup | Tiempo de output |
|-------|----------------|------------------|
| Prompt 1 | 3 min | 30 seg |
| Prompt 2 | 5 min | 45 seg |
| Prompt 3 | 3 min | 60 seg |
| Prompt 4 | 2 min | 30 seg |
| **Total por ciclo** | **~13 min** | **~3 min** |

Versus el proceso manual equivalente: 4–6 horas por ciclo completo.
