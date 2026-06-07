# Prompt 2 — Diagnóstico gratuito personalizado

## Cuándo usar este prompt

Cuando el prospecto responde al primer contacto y acepta hablar. Se corre **antes de la primera reunión o justo después** de una conversación inicial donde recopilas información.

## Tiempo estimado de uso

5 minutos para recopilar info + 1 minuto de setup = diagnóstico listo para compartir.

## Variables requeridas

| Variable | Fuente | Descripción |
|----------|--------|-------------|
| `[OUTPUT PROMPT 1]` | Prompt 1 | Pega el Perfil Rápido y Señales de Dolor |
| `[SUS RESPUESTAS]` | Conversación | Lo que dijo el prospecto en el primer contacto |
| `[HERRAMIENTAS]` | Conversación | Qué software o procesos usa actualmente |
| `[DATOS]` | Conversación | Números, volúmenes o métricas que mencionó |
| `[ÁREA SAAS]` | Conocimiento propio | El área de especialización de tu SaaS |

## El prompt

```
Actúa como un consultor senior independiente especializado en [ÁREA SAAS].
No eres vendedor — eres un experto externo que diagnostica problemas operativos.

Con base en lo que sé de este prospecto, crea un DIAGNÓSTICO GRATUITO
que lo deje pensando "esto es exactamente lo que me pasa".

Estructura obligatoria:

1. SITUACIÓN ACTUAL
   Describe en espejo lo que probablemente vive día a día.
   Habla de su realidad, no de nuestra solución.
   Máximo 3 párrafos. Tono empático, no condescendiente.

2. PROBLEMAS IDENTIFICADOS
   Tres problemas concretos con impacto cuantificado:
   - Problema: [qué pasa]
   - Impacto: [en tiempo, dinero o eficiencia]
   - Por qué no se resuelve solo: [raíz del problema]

3. BENCHMARK
   Cómo está esta empresa vs. empresas similares del sector
   que ya resolvieron estos problemas.
   Da una cifra o referencia concreta. Sin inventar.

4. OPORTUNIDAD DE MEJORA
   Qué podría lograr en los próximos 90 días si actúa ahora.
   Sé específico: tiempo ahorrado, costo evitado, resultado esperado.

5. PRÓXIMOS PASOS RECOMENDADOS
   Tres acciones concretas que el prospecto podría tomar.
   NO vendas el producto todavía. Sugiere el camino, no la compra.

═══════════════════════════════════════════════════════════
CONTEXTO DEL PROSPECTO:

[OUTPUT PROMPT 1 — pega el Perfil Rápido y Señales de Dolor aquí]

INFORMACIÓN ADICIONAL RECOPILADA EN LA CONVERSACIÓN:
- Qué dijo el prospecto: [SUS RESPUESTAS]
- Herramientas que usa actualmente: [HERRAMIENTAS]
- Métricas o números que mencionó: [DATOS]
═══════════════════════════════════════════════════════════

Reglas de respuesta:
- Tono: consultor objetivo, no vendedor.
- Máximo 450 palabras en total.
- Si no tienes suficiente información para cuantificar algo,
  usa rangos estimados y aclara que son estimaciones.
- No uses jerga técnica que el prospecto no haya usado primero.
```

## Output esperado

El modelo genera un documento de diagnóstico de 5 secciones, listo para:
- Enviarlo como mensaje largo en WhatsApp o email
- Convertirlo en un PDF de 1 página
- Usarlo como base para una presentación de 5 slides

## Cómo entregarlo al prospecto

### Opción A — Por escrito (asincrónico)
Envía el diagnóstico por email con el asunto:
`"Tu diagnóstico — [Empresa] · [Fecha]"`

Añade esta línea al inicio:
> "Basado en lo que conversamos, preparé esto para ti. Toma 3 minutos leerlo y me dices si le pegó o si me fui por las ramas."

### Opción B — En reunión (sincrónico)
Comparte pantalla con el diagnóstico y léanlo juntos.
El objetivo: que el prospecto diga "sí, exactamente" al menos 2 veces.
Cuando eso pasa, estás listo para el Prompt 3.

### Señales de que el diagnóstico funcionó
- Agrega detalles que tú no sabías ("y también pasa que...")
- Pregunta cómo se resolvería
- Pide hablar con alguien más de su equipo
- Pide una propuesta

## Qué hacer con el output

1. Guarda el diagnóstico completo — es el input principal del **Prompt 3**
2. Anota la reacción del prospecto (positiva, con objeciones, neutral)
3. Guarda en `prospects/{empresa}/output-prompt-02.md`

---

← Anterior: [Prompt 1 — Analizador de prospecto](01-analizador-prospecto.md)  
→ Siguiente: [Prompt 3 — Propuesta y cierre](03-propuesta-cierre.md)
