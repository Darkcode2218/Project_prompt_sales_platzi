# Guía del equipo — Cómo usar este sistema

## Propósito

Este sistema existe para que cualquier persona del equipo pueda manejar un prospecto de principio a fin sin tener que pensar desde cero cómo redactar, qué decir o cómo estructurar una propuesta.

No es automatización. Es **estructura**. El modelo propone, tú decides.

---

## Regla de oro

> El sistema genera el borrador. Tú eres el autor.
>
> Siempre revisa el output antes de enviarlo. Ajusta el tono si sientes que no suena como tú. Agrega contexto si falta algo. El modelo no te reemplaza — te ahorra el 80% del tiempo.

---

## Qué IA usar

Este sistema funciona con cualquiera de estas herramientas:

| Herramienta | Cuándo preferirla |
|-------------|-------------------|
| **Claude** | Para diagnósticos y propuestas (mejor razonamiento largo) |
| **ChatGPT** | Para mensajes cortos y scripts de llamada |
| **Gemini** | Si ya usas Google Workspace |
| **Copilot** | Si tu empresa usa Microsoft 365 |
| **Perplexity** | Si necesitas datos del sector del prospecto antes del diagnóstico |

No hay una respuesta correcta. Usa la que ya tienes o la que te da mejores resultados para cada etapa.

---

## Flujo paso a paso

### Etapa 1 — Nuevo prospecto (Prompt 1)

**Quién lo usa:** Cualquier persona que identifica un prospecto nuevo  
**Cuándo:** Antes de escribirle al prospecto  
**Tiempo:** 5 minutos

1. Abre `prompts/01-analizador-prospecto.md`
2. Rellena las variables en `[CORCHETES]`
3. Pega el prompt completo en la IA
4. Revisa los 3 mensajes generados
5. Elige el canal donde contactarás al prospecto y envía el mensaje

**Guarda:** El output en `prospects/{empresa}/output-prompt-01.md`

---

### Etapa 2 — El prospecto respondió (Prompt 2)

**Quién lo usa:** La persona que está manejando el prospecto  
**Cuándo:** Después de la primera conversación, antes de la reunión  
**Tiempo:** 8 minutos (incluye tiempo de recopilar la info de la conversación)

1. Anota lo que dijo el prospecto: qué herramientas usa, qué métricas mencionó, qué problemas reconoció
2. Abre `prompts/02-diagnostico-gratuito.md`
3. Pega el output del Prompt 1 donde indica
4. Agrega las notas de la conversación
5. Revisa el diagnóstico generado antes de enviarlo

**Guarda:** El output en `prospects/{empresa}/output-prompt-02.md`

---

### Etapa 3 — El prospecto quiere seguir (Prompt 3)

**Quién lo usa:** La persona responsable del cierre  
**Cuándo:** Cuando el prospecto pide una propuesta o pregunta cómo funciona  
**Tiempo:** 5 minutos

1. Anota la reacción al diagnóstico, la objeción principal y señales de urgencia/presupuesto
2. Abre `prompts/03-propuesta-cierre.md`
3. Pega el output del Prompt 2 donde indica
4. Agrega el contexto de la reacción
5. Usa el script generado para preparar la reunión de cierre

**Guarda:** El output en `prospects/{empresa}/output-prompt-03.md`

---

### Etapa 4 — El cliente está cerrado (Prompt 4)

**Quién lo usa:** La persona de customer success o quien maneje la relación  
**Cuándo:** El primer día de cada mes, por cada cliente activo  
**Tiempo:** 3 minutos por cliente

1. Revisa el estado del cliente: uso, último contacto, señales recientes
2. Abre `prompts/04-retencion-upsell.md`
3. Rellena los datos del cliente
4. Revisa el health check y la secuencia de mensajes
5. Agenda los 4 mensajes en tu calendario

**Guarda:** El output en `prospects/{empresa}/output-prompt-04-{mes-año}.md`

---

## Carpeta del prospecto

Cada prospecto tiene su propia carpeta en `prospects/`. Usa el template en `prospects/templates/nuevo-prospecto.md` para crear una carpeta nueva.

```
prospects/
└── logistica-agil/
    ├── 00-datos-prospecto.md      ← info base del prospecto
    ├── output-prompt-01.md        ← análisis + mensajes iniciales
    ├── output-prompt-02.md        ← diagnóstico
    ├── output-prompt-03.md        ← propuesta + script
    └── output-prompt-04-jun25.md  ← plan de retención (por mes)
```

---

## Errores comunes a evitar

| Error | Por qué pasa | Cómo evitarlo |
|-------|-------------|---------------|
| Enviar el mensaje sin revisar | Prisa | 30 segundos de lectura antes de enviar |
| Poner variables vagas como "[buen prospecto]" | No hay info real | Si no tienes el dato, busca antes de correr el prompt |
| Usar el mismo output para dos prospectos diferentes | El output parece genérico | Cada prospecto necesita sus propias variables |
| Copiar el diagnóstico textual sin ajustar | Suena a plantilla | Personaliza al menos el primer párrafo |
| No guardar los outputs | Se pierde el contexto para el siguiente prompt | Carpeta del prospecto, siempre |

---

## Preguntas frecuentes

**¿Puedo usar este sistema para prospectos que no son SaaS?**  
Sí, con ajustes menores en la descripción del producto. La estructura del sistema aplica a cualquier venta consultiva.

**¿Qué hago si el output no me convence?**  
Agrega más contexto en las variables y vuelve a correr. El 90% de los casos donde el output es malo, la causa es una variable vaga o incompleta.

**¿Puedo modificar los prompts?**  
Sí, y se recomienda hacerlo conforme aprendes qué funciona mejor para tu industria y estilo de venta. Guarda las versiones modificadas con un nombre diferente.

**¿Qué IA es mejor para cada prompt?**  
Claude funciona muy bien para los Prompts 2 y 3 (razonamiento largo). Para el Prompt 1, cualquier IA funciona. Para el Prompt 4, la IA que mejor conozca el contexto de tu cliente.

---

## Resultado esperado

| Métrica | Antes del sistema | Con el sistema |
|---------|------------------|----------------|
| Tiempo por primer mensaje | 20–40 min | 3–5 min |
| Tiempo por diagnóstico | 60–90 min | 10–15 min |
| Tiempo por propuesta | 90–120 min | 15–20 min |
| Tiempo por plan de retención | 30–45 min | 5–8 min |
| **Total por ciclo completo** | **~5 horas** | **~45 minutos** |

*Con 5 prospectos activos por semana, el ahorro estimado es de 15–20 horas semanales por persona del equipo.*
