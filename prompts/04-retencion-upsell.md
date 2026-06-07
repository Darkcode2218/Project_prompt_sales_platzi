# Prompt 4 — Retención + upsell + rescate de churn

## Cuándo usar este prompt

Una vez que el cliente está cerrado. Se ejecuta **cada 30 días** para cada cliente activo.
También se puede usar puntualmente si detectas señales de riesgo antes de los 30 días.

## Tiempo estimado de uso

2 minutos para actualizar los datos del cliente = plan de 30 días listo.

## Variables requeridas

| Variable | Fuente | Descripción |
|----------|--------|-------------|
| `[NOMBRE Y EMPRESA]` | CRM o carpeta del cliente | Nombre del contacto y empresa |
| `[PLAN]` | Contrato | El plan o tier que contrató |
| `[TIEMPO]` | Fecha de cierre | Cuánto tiempo lleva como cliente |
| `[ÚLTIMO CONTACTO]` | Historial | Fecha y resumen de la última interacción |
| `[SEÑALES]` | Observación | Comportamiento reciente: uso, silencio, quejas, expansión |

## El prompt

```
Actúa como un Customer Success Manager con experiencia en retención de SaaS.
Conoces la diferencia entre un cliente que va a cancelar y uno que está
listo para crecer. Tu trabajo: ayudarme a actuar antes de que sea tarde.

El cliente lleva [TIEMPO] con nosotros. Genera el plan de los próximos 30 días.

1. HEALTH CHECK (semáforo del cliente)
   - Estado: Verde / Amarillo / Rojo
   - Señales que lo justifican
   - Riesgo principal identificado
   - Oportunidad principal identificada

2. SECUENCIA DE 4 SEMANAS (mensajes listos para copiar y pegar)

   Semana 1 — Check-in genuino
   Un mensaje que no suene a seguimiento comercial.
   Que muestre que recuerdas algo concreto de su contexto.

   Semana 2 — Quick win o caso de éxito
   Comparte algo relevante para SU industria o tamaño.
   Que piense "esto me lo mandan porque me conocen, no porque tienen un newsletter".

   Semana 3 — Exploración de expansión
   Si el health check es verde, introduce sutilmente una oportunidad.
   Si es amarillo, consolida antes de expandir.

   Semana 4 — Revisión de resultados
   Un mensaje para abrir conversación sobre qué logró este mes.
   Datos concretos si los tienes. Pregunta abierta si no.

3. MENSAJE DE UPSELL (solo si health check es verde)
   Cómo presentarle el siguiente plan o feature sin que suene a venta.
   El ángulo: "ya que estás logrando X, hay algo que te daría Y también".

4. MENSAJE DE RESCATE (si health check es rojo o amarillo fuerte)
   Para recuperar al cliente sin sonar desesperado.
   El ángulo: no defensivo, no con descuentos inmediatos.
   Primero entender, después resolver.

═══════════════════════════════════════════════════════════
DATOS DEL CLIENTE:
- Nombre y empresa: [NOMBRE Y EMPRESA]
- Plan contratado: [PLAN]
- Tiempo como cliente: [TIEMPO]
- Último contacto (fecha y qué se habló): [ÚLTIMO CONTACTO]
- Señales de uso o comportamiento observadas: [SEÑALES]
═══════════════════════════════════════════════════════════

Reglas de respuesta:
- Los mensajes deben sonar como los escribió una persona, no un sistema.
- Nada de "como acordamos en nuestra última llamada" — suena a plantilla.
- El mensaje de rescate no menciona cancelación ni hace concesiones sin hablar primero.
- Si no tienes suficiente info sobre el uso del cliente, dímelo
  y propón qué información necesitaría para hacer el plan bien.
```

## Señales de cada estado de salud

### Verde — cliente sano, listo para crecer
- Usa el producto regularmente
- Tiene resultados concretos para compartir
- Responde rápido cuando le escribes
- Ha referido o mencionado el producto con alguien más

### Amarillo — cliente en riesgo moderado
- Uso irregular o decreciente
- No responde con la misma velocidad que antes
- Mencionó algún problema sin dar seguimiento
- Su empresa está pasando por un cambio interno

### Rojo — cliente en riesgo real de churn
- Sin uso en los últimos 15+ días
- No responde a mensajes
- Mencionó que "lo están evaluando internamente"
- Cambio de contacto principal sin presentación del nuevo

## Cadencia recomendada

```
Día 1 del mes  →  Health check + preparar mensajes de las 4 semanas
Semana 1       →  Enviar mensaje de check-in
Semana 2       →  Enviar quick win o caso de éxito
Semana 3       →  Enviar mensaje de expansión (si aplica)
Semana 4       →  Enviar revisión de resultados
Día 28-30      →  Volver a correr Prompt 4 para el siguiente mes
```

## Qué hacer con el output

1. Agenda los 4 mensajes en tu calendario con un recordatorio por semana
2. Personaliza cada mensaje antes de enviarlo — el modelo es el borrador, tú eres el autor
3. Si el health check es rojo, no esperes a la semana 1: actúa en las siguientes 48 horas
4. Guarda el plan en `prospects/{empresa}/output-prompt-04-{mes}.md`

---

← Anterior: [Prompt 3 — Propuesta y cierre](03-propuesta-cierre.md)  
← Inicio: [README](../README.md)
