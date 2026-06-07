# Prompt 1 — Analizador de prospecto + primer contacto

## Cuándo usar este prompt

Al identificar un prospecto nuevo — ya sea en LinkedIn, Instagram, por referido o por cualquier otro canal. Se corre **antes de escribirle** al prospecto.

## Tiempo estimado de uso

2 minutos para rellenar variables + 30 segundos de espera = mensaje listo para enviar.

## Variables requeridas

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `[NOMBRE Y EMPRESA]` | Nombre completo y empresa del prospecto | "Carlos Méndez — Logística Ágil SRL" |
| `[INDUSTRIA]` | Sector o industria donde opera | "Logística y distribución, México" |
| `[TAMAÑO]` | Tamaño aproximado de la empresa | "40 empleados, operación regional" |
| `[OBSERVACIÓN]` | Algo concreto que viste de él/ella | "Publicó quejándose de coordinar rutas por WhatsApp" |
| `[PROBLEMA DETECTADO]` | El problema que probablemente tiene | "Sin visibilidad de flota en tiempo real" |
| `[DESCRIPCIÓN SAAS]` | Qué hace tu producto y para quién | "Plataforma de gestión de flota. Clientes ahorran 6h/semana por operador" |

## El prompt

```
Actúa como un experto en ventas de SaaS con 10 años cerrando negocios B2B y B2C.
Tu estilo es consultivo, directo y nunca suenas a vendedor típico.

Analiza este prospecto y entregame exactamente esto:

1. PERFIL RÁPIDO
   Cinco puntos clave sobre su situación actual (empresa, rol, contexto).

2. SEÑALES DE DOLOR
   Tres señales que indican que necesita nuestra solución,
   con explicación de por qué.

3. ÁNGULO DE ENTRADA
   El ángulo más efectivo para este perfil específico.
   ¿Qué le duele más? ¿Qué le importa? ¿Cómo enmarco la conversación?

4. MENSAJES DE PRIMER CONTACTO (uno por canal, listos para copiar y pegar):

   — LinkedIn (máx 280 caracteres, sin sonar a vendedor,
                sin "espero que estés bien")
   — Email (asunto de 6 palabras máx + cuerpo de 4 líneas)
   — WhatsApp (2 párrafos, tono cercano, no corporativo)

═══════════════════════════════════════════════════════════
DATOS DEL PROSPECTO:
- Nombre / empresa: [NOMBRE Y EMPRESA]
- Industria: [INDUSTRIA]
- Tamaño aproximado: [TAMAÑO]
- Lo que observé de él/ella: [OBSERVACIÓN]
- Problema que probablemente tiene: [PROBLEMA DETECTADO]

NUESTRO SAAS:
[DESCRIPCIÓN SAAS]
═══════════════════════════════════════════════════════════

Reglas de respuesta:
- Nada de plantillas genéricas. Cada mensaje debe sentirse escrito a mano.
- No menciones el producto en el primer contacto. Solo abre la conversación.
- Si no tienes suficiente info para algo, dímelo en lugar de inventar.
```

## Output esperado

```
1. PERFIL RÁPIDO
   - Director de Operaciones nuevo (3 meses en el cargo)
   - Empresa mediana con operación regional
   - Usa herramientas informales (WhatsApp, Excel) para coordinar
   - Quiere demostrar impacto rápido en su nuevo rol
   - Presión por eficiencia operativa sin aumentar headcount

2. SEÑALES DE DOLOR
   - Publicó públicamente el problema → ya reconoce que es un dolor
   - Nuevo en el cargo → quiere victorias rápidas
   - Escala regional → la descoordinación tiene costo directo en tiempo y dinero

3. ÁNGULO DE ENTRADA
   No atacar el problema técnico sino el costo invisible.
   Carlos necesita demostrar resultados en los primeros 90 días.
   El ángulo es: "¿cuánto te está costando lo que ya sabes que está roto?"

4. MENSAJES:

   LinkedIn:
   "Carlos — vi tu post sobre la coordinación por WhatsApp.
   Justo estoy hablando con directores de operaciones que pasaron
   por lo mismo. ¿Vale la pena 15 minutos?"

   Email:
   Asunto: "Logística Ágil y los 6 WhatsApps por entrega"
   [cuerpo completo generado por el modelo]

   WhatsApp:
   [mensaje generado por el modelo]
```

## Qué hacer con el output

1. Guarda el "Perfil Rápido" y las "Señales de Dolor" — son el input directo del **Prompt 2**
2. Elige el mensaje del canal donde encontraste al prospecto
3. Revísalo antes de enviar (el modelo propone, tú decides)
4. Guarda el output en `prospects/{empresa}/output-prompt-01.md`

## Reglas por canal

### LinkedIn
- Máximo 280 caracteres
- Sin "espero que estés bien" ni saludos corporativos
- Referencia algo concreto que dijo o publicó
- Termina con una pregunta, no con un CTA de venta

### Email
- Asunto: máximo 6 palabras, sin emojis, que genere curiosidad
- Cuerpo: 4 líneas máximo
- Última línea: una sola pregunta abierta

### WhatsApp
- 2 párrafos
- Tono humano, no corporativo
- Primera línea sin saludos formales
- Cierra con pregunta abierta

## Lo que NUNCA debe aparecer en un primer mensaje

- "Espero que este mensaje te encuentre bien"
- "Somos líderes en el mercado de..."
- "Me gustaría presentarte nuestra solución"
- Cualquier frase que el prospecto pueda predecir antes de leerla

---

← Inicio del sistema  
→ Siguiente: [Prompt 2 — Diagnóstico gratuito](02-diagnostico-gratuito.md)
