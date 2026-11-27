# Marco de métricas para agentes de IA

Cómo defino si un agente de IA funciona, a partir de mi trabajo como Product Owner de un agente que automatiza tareas de un software contable pidiéndolas en lenguaje natural.

> Los ejemplos son **ilustrativos y genéricos**. No contienen datos ni umbrales reales de ninguna empresa.

## La idea en una frase

Un agente no tiene éxito porque se use, sino porque **resuelve tareas y el usuario vuelve a confiarle otras**. Todo el marco gira en torno a eso.

## Las cuatro capas

```
            ┌──────────────────────────┐
            │     North Star Metric     │  ← el valor que obtiene el usuario
            └────────────▲─────────────┘
                         │ la empujan
   ┌─────────────────────┴─────────────────────┐
   │             Métricas de input              │  ← lo que el equipo puede mover
   └─────────────────────▲─────────────────────┘
                         │ sin romper
   ┌─────────────────────┴─────────────────────┐
   │                Guardrails                  │  ← calidad, seguridad, confianza
   └─────────────────────▲─────────────────────┘
                         │ medidos con
   ┌─────────────────────┴─────────────────────┐
   │        Evals, trazas y QA automatizado      │  ← por qué pasa lo que pasa
   └────────────────────────────────────────────┘
```

### 1. North Star Metric

Debe reflejar valor repetido, no actividad.

| Mala North Star | Por qué | Mejor alternativa |
|---|---|---|
| Mensajes enviados al agente | Sube aunque el agente no ayude, o justamente porque no ayuda (el usuario reformula). | **Usuarios con al menos una tarea exitosa en la semana y al menos otra en alguna de las tres semanas anteriores.** |
| Usuarios que abren el agente | Mide curiosidad, no valor. | |

La segunda condición (otra tarea exitosa en las semanas anteriores) separa a quien probó el agente una vez de quien ya lo incorporó a su trabajo.

### 2. Métricas de input

Las palancas que el equipo sí puede mover cada semana.

| Métrica | Qué palanca representa |
|---|---|
| % de usuarios nuevos con una tarea exitosa en sus primeros 7 días | Activación: ¿el agente entrega valor pronto? |
| % de usuarios que vuelven al agente y tienen éxito | Retención con valor, no solo retorno |
| Usuarios activos semanales del agente | Alcance |
| Tasa de éxito por caso de uso | Dónde invertir: qué tareas resuelve bien y cuáles no |

### 3. Guardrails

En contabilidad un error cuesta confianza. Crecer nunca puede romper eso.

| Guardrail | Qué protege |
|---|---|
| Tasa de éxito de tareas | Que el agente haga lo que se le pide |
| Errores, *stops* y latencia | Que la experiencia no se degrade al escalar |
| Acciones fuera de permiso | Que el agente nunca haga algo que el usuario no podría hacer |
| Tareas deshechas o corregidas por el usuario | Que «éxito» no esconda resultados incorrectos |

Regla de decisión: **si la North Star sube pero un guardrail se rompe, no se escala.** Primero se corrige.

### 4. Evals, trazas y QA

Las métricas dicen *qué* pasa; las trazas dicen *por qué*.

- **Evals** sobre un conjunto de casos de uso representativos, antes de cada cambio relevante.
- **Observabilidad y trazas** de cada ejecución (por ejemplo, con Arize Phoenix) para ver en qué paso falla el agente: entender la petición, elegir la herramienta, ejecutarla o responder.
- **QA automatizado multiagente**, que corre a diario. Ver [qa-multiagente-demo](https://github.com/jcerpamonrroy/qa-multiagente-demo).

## Cómo decido con esto

| Señal | Decisión |
|---|---|
| North Star ↑ y guardrails estables | Ampliar casos de uso o llevar el agente a más usuarios |
| Input de activación ↓ | Revisar el onboarding del agente: ¿el usuario sabe qué puede pedirle? |
| Tasa de éxito ↓ en un caso de uso | Mirar trazas de ese caso y priorizar la causa raíz |
| Acciones fuera de permiso > 0 | Parar y corregir antes de cualquier otra cosa |

## Plantilla

Hay una plantilla en blanco en [`plantilla.md`](plantilla.md) para aplicar el marco a otro agente.

## Licencia

[CC BY 4.0](LICENSE): puedes usarlo y adaptarlo citando la autoría.
