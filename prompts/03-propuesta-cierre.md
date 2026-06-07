# Prompt 3 — Propuesta comercial + script de cierre

## Cuándo usar este prompt

Cuando el prospecto reacciona positivamente al diagnóstico y pide saber cómo lo resolverías.
Esta es la etapa de cierre — el prospecto ya sabe que tiene un problema, ahora evalúa si tú eres la solución.

## Tiempo estimado de uso

3 minutos para completar el contexto = propuesta + script completos.

## Variables requeridas

| Variable | Fuente | Descripción |
|----------|--------|-------------|
| `[OUTPUT PROMPT 2]` | Prompt 2 | El diagnóstico completo que ya le entregaste |
| `[REACCIÓN]` | Tu observación | Cómo respondió al diagnóstico |
| `[OBJECIÓN]` | Tu observación | La duda o resistencia principal que expresó |
| `[SEÑALES]` | Tu observación | Urgencia, presupuesto o influencia que detectaste |

## El prompt

```
Actúa como un closer de ventas SaaS con experiencia en cierres consultivos.
El prospecto ya recibió el diagnóstico y está evaluando si comprar.
Tu trabajo: darme todo lo que necesito para cerrar esta venta esta semana.

Genera:

1. PROPUESTA PERSONALIZADA
   - Título que conecte con el dolor principal del prospecto
     (no "Propuesta Comercial", algo que resuene con su realidad)
   - Solución exacta: cómo nuestra plataforma resuelve exactamente
     lo que diagnosticamos (máximo 4 puntos)
   - ROI estimado: qué puede esperar en 30, 60 y 90 días
   - Plan de implementación en 3 fases con tiempos reales
   - La inversión presentada como decisión, no como precio
     ("la inversión mensual para una empresa de tu tamaño es X,
     lo que significa que en Y días ya se amortiza")

2. SCRIPT DE REUNIÓN DE CIERRE (20 minutos exactos)
   - Min 0–2: apertura y rapport (una pregunta para arrancar)
   - Min 2–7: revisión del diagnóstico juntos (cómo guiar esta parte)
   - Min 7–15: presentación de la solución (qué mostrar, qué decir)
   - Min 15–20: cierre y manejo de objeciones (frases exactas)

3. MANEJO DE OBJECIONES (respuesta lista para cada una)
   - "Es muy caro" / "No tenemos presupuesto ahora"
   - "Lo tengo que consultar con alguien" / "No decido solo"
   - "Ahora no es el momento" / "Estamos en una época complicada"

4. EMAIL DE SEGUIMIENTO POST-REUNIÓN
   Máximo 5 líneas. Para enviar en las próximas 2 horas
   después de la reunión.

═══════════════════════════════════════════════════════════
DIAGNÓSTICO QUE YA ENTREGUÉ:
[OUTPUT PROMPT 2]

CONTEXTO DE LA SITUACIÓN ACTUAL:
- Cómo reaccionó al diagnóstico: [REACCIÓN]
- Objeción o resistencia principal detectada: [OBJECIÓN]
- Señales de urgencia, presupuesto o autoridad de decisión: [SEÑALES]
═══════════════════════════════════════════════════════════

Reglas de respuesta:
- La propuesta debe conectar con sus palabras, no con jerga de ventas.
- El ROI debe ser conservador. Si no tengo datos, usa rangos y acláralo.
- El script debe fluir como conversación, no como presentación.
- Las respuestas a objeciones: sin argumentar, sin presionar.
  El objetivo es devolver la conversación al valor, no ganar el debate.
```

## Estructura del email post-reunión

```
Asunto: "Lo que hablamos hoy — [Empresa]"

[Nombre],

Gracias por el tiempo. Resumo los tres puntos clave que tocamos:

1. [problema principal reconocido por el prospecto]
2. [solución que propusiste]
3. [próximo paso acordado o pendiente]

Si necesitas algo más antes de [fecha límite], aquí estoy.

[Tu nombre]
```

## Señales de que el cierre está listo

| Señal | Qué significa |
|-------|---------------|
| "¿Cuándo podríamos empezar?" | Comprador mental. Cierra ya. |
| "¿Tienen algo más básico?" | Interés real, ajuste de expectativas. |
| "Lo veo, pero tengo que consultarlo" | Hay un decisor más. Pide la reunión conjunta. |
| "Mándame algo por escrito" | Quiere material. El email post-reunión es clave. |
| Silencio después de la reunión | Usa el email de seguimiento. Espera 48 horas antes de llamar. |

## Qué hacer con el output

1. Usa la propuesta para preparar el material que llevarás a la reunión
2. Estudia el script antes de la llamada — no lo leas en vivo
3. Ten las respuestas a objeciones impresas o a la vista
4. Envía el email post-reunión en máximo 2 horas después de terminar
5. Guarda todo en `prospects/{empresa}/output-prompt-03.md`

---

← Anterior: [Prompt 2 — Diagnóstico gratuito](02-diagnostico-gratuito.md)  
→ Siguiente: [Prompt 4 — Retención y upsell](04-retencion-upsell.md)
