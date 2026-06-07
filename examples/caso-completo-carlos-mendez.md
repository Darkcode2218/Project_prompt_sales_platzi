# Caso completo — Carlos Méndez / Logística Ágil SRL

> Este ejemplo muestra cómo fluyen los 4 prompts con un prospecto ficticio de principio a fin.
> Úsalo para entender el sistema antes de aplicarlo con prospectos reales.

---

## El prospecto

**Nombre:** Carlos Méndez  
**Empresa:** Logística Ágil SRL  
**Rol:** Director de Operaciones (nuevo, 3 meses en el cargo)  
**Industria:** Logística y distribución, México  
**Tamaño:** ~40 empleados, operación regional  
**Canal donde apareció:** LinkedIn

---

## Prompt 1 — Variables rellenas

```
DATOS DEL PROSPECTO:
- Nombre / empresa: Carlos Méndez — Logística Ágil SRL
- Industria: Logística y distribución, México
- Tamaño aproximado: 40 empleados, operación regional
- Lo que observé de él/ella: Publicó en LinkedIn quejándose de que sus
  rutas de entrega se coordinan por WhatsApp y Excel. Tiene 3 meses
  como nuevo Director de Operaciones.
- Problema que probablemente tiene: Coordinación ineficiente de flota,
  pérdida de tiempo en seguimiento manual, sin visibilidad en tiempo real.

NUESTRO SAAS:
Plataforma de gestión de flota que centraliza rutas, asignaciones y
seguimiento en tiempo real. Clientes promedio ahorran 6 horas semanales
por operador.
```

## Output del Prompt 1

**Perfil rápido:**
- Director de Operaciones nuevo (3 meses) con presión de demostrar resultados
- Empresa mediana con operación regional y flota propia
- Usa WhatsApp y Excel para coordinación — proceso manual e informal
- Reconoció públicamente el problema → ya pasó la etapa de negación
- Contexto de crecimiento: operación regional implica múltiples destinos

**Señales de dolor:**
- Publicó públicamente sobre el caos → el dolor ya es visible para él y para su equipo
- Nuevo en el cargo → necesita victorias rápidas para legitimar su posición
- Coordinación por WhatsApp a escala regional → errores y tiempo perdido medibles

**Ángulo de entrada:**
No atacar el problema técnico (Excel/WhatsApp), sino el costo invisible en su reputación como nuevo director. El ángulo es: ¿cuánto te cuesta operacionalmente lo que ya sabes que está roto?

**Mensajes generados:**

*LinkedIn:*
> "Carlos — vi tu post sobre la coordinación por WhatsApp. Justo estoy hablando con directores de operaciones que pasaron exactamente por lo mismo. ¿Vale la pena 15 minutos?"

*Email:*
> **Asunto:** "Logística Ágil y los 6 WhatsApps por entrega"
>
> Carlos, vi tu post. Me llamó la atención porque coordinar rutas por WhatsApp a escala regional tiene un costo que no siempre aparece en el Excel.
>
> Trabajo con empresas de logística que resolvieron esto — algunas redujeron 40% el tiempo de coordinación en 60 días.
>
> ¿Tiene sentido comparar números la próxima semana?

*WhatsApp:*
> "Carlos, vi lo que publicaste sobre las rutas y WhatsApp. Trabajo con operaciones de logística regional que pasaron exactamente por eso.
>
> Hay algo que quizás te sirve ver. ¿Puedo mandarte algo corto esta semana?"

---

## Prompt 2 — Variables rellenas

*(Carlos respondió al mensaje de LinkedIn con: "Sí, pasa. Aquí usamos WhatsApp para todo — 3 supervisores, 12 conductores, y a veces se pierde info. Usamos TMS básico pero no se integra con nada. El mes pasado tuvimos 4 entregas fallidas por mala coordinación.")*

```
[OUTPUT PROMPT 1 — Perfil Rápido y Señales de Dolor copiados arriba]

INFORMACIÓN ADICIONAL RECOPILADA EN LA CONVERSACIÓN:
- Qué dijo el prospecto: 3 supervisores, 12 conductores, info se pierde,
  TMS básico sin integración, 4 entregas fallidas el mes pasado.
- Herramientas que usa actualmente: WhatsApp para coordinación,
  TMS básico (sin nombre), Excel para seguimiento.
- Métricas o números que mencionó: 4 entregas fallidas en el último mes,
  operación regional con ~15 personas en campo.
```

## Output del Prompt 2

**Diagnóstico Gratuito — Logística Ágil SRL**

**1. Situación actual**
Logística Ágil opera con una realidad común en empresas de tu tamaño: las herramientas crecieron junto con la operación, pero no al mismo ritmo. Tres supervisores coordinan doce conductores a través de WhatsApp — lo que funciona cuando el equipo es pequeño se convierte en una fuente de ruido e inconsistencia cuando la operación escala regionalmente.

El TMS básico que usan cumple su función de registro, pero al no integrarse con la coordinación en campo, crea una brecha: lo que pasa en tiempo real y lo que queda documentado son dos historias distintas.

**2. Problemas identificados**

- **Problema:** Coordinación fragmentada entre WhatsApp y TMS  
  **Impacto:** Cada entrega fallida tiene un costo directo (reentrega, cliente insatisfecho, combustible extra). Con 4 entregas fallidas en un mes, el costo estimado supera los $8,000–12,000 MXN en reoperación, sin contar el impacto en la relación con el cliente.  
  **Raíz:** No hay una fuente única de verdad que supervisores y conductores compartan en tiempo real.

- **Problema:** Tiempo de supervisores absorbido en seguimiento manual  
  **Impacto:** Cada supervisor dedica estimados 1.5–2 horas diarias a rastrear estados vía WhatsApp. Son 30+ horas/mes por supervisor que podrían redirigirse a decisiones estratégicas.  
  **Raíz:** Sin visibilidad automática, el seguimiento se hace por llamada o mensaje — proceso reactivo, no proactivo.

- **Problema:** Sin trazabilidad real de lo que ocurre en campo  
  **Impacto:** Cuando algo falla, es difícil identificar si el error fue en la asignación, en el tráfico, en el conductor o en el cliente. La mejora es lenta porque el diagnóstico también lo es.  
  **Raíz:** Los registros están dispersos entre WhatsApp, Excel y el TMS, sin correlación automática.

**3. Benchmark**
Empresas de logística regional con 10–20 vehículos que adoptaron plataformas de coordinación integradas reportan, en promedio:
- Reducción del 35–50% en entregas fallidas en los primeros 60 días
- 6 horas menos de coordinación manual por operador por semana
- Tiempo de respuesta ante incidencias reducido de 45 min a menos de 10 min

**4. Oportunidad de mejora**
Si en los próximos 90 días Logística Ágil centraliza la coordinación entre supervisores y conductores, el escenario realista es:
- Eliminar 3 de las 4 entregas fallidas mensuales (ahorro directo: $6,000–9,000 MXN/mes)
- Liberar ~15 horas/semana entre los 3 supervisores para trabajo de mayor valor
- Tener visibilidad completa del estado de cada entrega sin un solo WhatsApp

**5. Próximos pasos recomendados**
1. Mapear el flujo actual de una entrega completa (desde asignación hasta confirmación) para identificar exactamente dónde se pierde la información
2. Cuantificar el costo real de las 4 entregas fallidas del mes pasado (reentrega + cliente + tiempo)
3. Evaluar si el TMS actual puede integrarse con una capa de coordinación o si conviene migrar a una solución unificada

---

## Prompt 3 — Variables rellenas

*(Carlos respondió al diagnóstico: "Esto es exactamente lo que pasa. El costo de las entregas fallidas no lo habíamos medido así. ¿Cómo lo resuelven ustedes?" Su objeción cuando preguntó: "¿Cuánto cuesta?" fue "el presupuesto lo aprueba mi CFO y no es fácil".)*

```
[OUTPUT PROMPT 2 — diagnóstico completo]

CONTEXTO DE LA SITUACIÓN ACTUAL:
- Cómo reaccionó al diagnóstico: "Esto es exactamente lo que pasa."
  Preguntó directamente cómo lo resolvemos. Alto nivel de reconocimiento.
- Objeción principal detectada: El presupuesto lo aprueba el CFO,
  no puede decidir solo.
- Señales de urgencia, presupuesto o autoridad: Nuevo en el cargo,
  quiere resultado rápido. El CFO es el decisor real.
  Empresa mediana — presupuesto existe pero necesita justificación.
```

## Output del Prompt 3 (fragmento)

**Propuesta: "Cero entregas perdidas por mala coordinación"**

*Solución específica para Logística Ágil:*
- Centralización de rutas y asignaciones en una sola plataforma
- App móvil para los 12 conductores (sin costo adicional de hardware)
- Dashboard en tiempo real para los 3 supervisores
- Integración con el TMS actual vía API (o migración asistida si no es posible)

*ROI para el CFO:*
> "La inversión mensual para una operación de 15 personas en campo es de $X MXN. En el primer mes, si eliminamos 3 de las 4 entregas fallidas actuales, el ahorro directo es de $6,000–9,000 MXN. La plataforma se paga sola en el primer mes."

**Script semana de cierre — minuto 15:**
> "Carlos, entiendo que el CFO necesita ver los números antes de aprobar. Lo que hacemos normalmente es preparar un resumen de una página con el escenario de retorno: cuánto cuesta ahora el problema, cuánto cuesta la solución, y en cuánto tiempo se cruzan. ¿Le mandamos eso directamente a él, o prefieres presentarlo tú?"

---

## Prompt 4 — Mes 1

*(Carlos cerró. Lleva 3 semanas como cliente. Uso regular del dashboard, pero los conductores aún usan WhatsApp en paralelo.)*

```
DATOS DEL CLIENTE:
- Nombre y empresa: Carlos Méndez — Logística Ágil SRL
- Plan contratado: Plan Pro (15 usuarios)
- Tiempo como cliente: 3 semanas
- Último contacto: Onboarding completado hace 10 días. Todo bien.
- Señales: Dashboard activo, pero conductores siguen usando WhatsApp
  en paralelo. Posible resistencia al cambio en campo.
```

## Output del Prompt 4

**Health check: Amarillo**  
*El problema no es de producto — es de adopción en campo. Si los conductores no migran de WhatsApp en las próximas 2-3 semanas, Carlos no verá los resultados que prometiste y el riesgo de churn en el mes 3 sube.*

**Semana 1:**
> "Carlos, ¿cómo va la semana? Vi que el dashboard está activo — bien. ¿Los supervisores ya lo tienen integrado en su rutina diaria o todavía lo están ajustando?"

**Semana 2:**
> "Carlos — una empresa de distribución similar a la tuya en Guadalajara hizo algo que funcionó muy bien para migrar a los conductores de WhatsApp a la app: le dieron acceso a los mejores conductores primero y los convirtieron en 'referentes'. En 2 semanas el resto lo adoptó solos. ¿Tienen a alguien así en el equipo?"

*(Semanas 3 y 4 generadas por el modelo en el output completo)*

---

*Este caso ilustra cómo cada prompt alimenta al siguiente y cómo el sistema se adapta a la realidad de cada prospecto.*
