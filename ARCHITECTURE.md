# Sistema Narrativo Visual Causal (SNVC)

## 1) Propósito y postura ontológica

El SNVC es un **motor visual de diseño narrativo sistémico**, no un generador textual. La unidad primaria es el **nodo causal activo**; la salida principal es una **topología narrativa ejecutable y validable**.

Principios no negociables:

1. La historia emerge de restricciones, costos y consecuencias.
2. Toda edición tiene propagación causal obligatoria.
3. La coherencia es verificable por reglas duras + métricas.
4. Romper reglas es posible solo como “excepción artística registrada” con costo sistémico.

---

## 2) Objetivos de producto

- Diseñar, simular e invalidar narrativas visuales para cine, cómic y videojuegos.
- Mantener consistencia multi-escala (escena → arco → acto → obra total).
- Proveer crítica estructural explícita (“esto no funciona”) con causalidad trazable.
- Habilitar exploración de variantes con versionado, comparación y penalizaciones cuantificadas.

---

## 3) Modelo conceptual (Core Domain)

### 3.1 Tipos de nodos canónicos

- `PlotNode` (argumento principal/secundario)
- `SceneNode` (inicio/desarrollo/clímax/consecuencia)
- `ActNode`
- `CharacterNode`
- `RelationshipNode`
- `ArcNode` (global/individual)
- `ConflictNode` (interno/externo)
- `WorldNode`
- `RuleNode` (explícita/implícita)
- `ThemeNode`
- `SymbolNode`
- `MotifNode`
- `ConsequenceNode` (corto/medio/largo plazo)

### 3.2 Contrato obligatorio de todo nodo

Ningún nodo existe sin este contrato:

```yaml
NodeContract:
  id: UUID
  type: Enum
  title: string
  state_current: NodeState
  state_history: [NodeStateSnapshot]
  dependencies_in: [NodeRef]
  dependencies_out: [NodeRef]
  activation_conditions: [Predicate]
  invalidation_conditions: [Predicate]
  mandatory_consequences: [ConsequenceRef]
  causal_in: [EdgeRef]
  causal_out: [EdgeRef]
  dramatic_weight: float(0..1)
  psychological_impact: float(-1..1)
  systemic_world_impact: float(-1..1)
  narrative_cost: float(0..1)
  irreversibility_level: int(0..5)
  artistic_break_flag: boolean
  artistic_break_justification: nullable<string>
```

### 3.3 Tipos de aristas

- `CAUSES` (A causa B)
- `ENABLES` (A habilita B)
- `BLOCKS` (A impide B)
- `REQUIRES` (B requiere A)
- `MIRRORS` (simetría temática/simbólica)
- `CONTRADICTS` (incompatibilidad explícita)
- `PAYS_OFF` (payoff de setup)
- `DEGRADES` (desgaste psicológico/moral)

Cada arista tiene: fuerza, latencia, reversibilidad, costo, evidencia.

---

## 4) Arquitectura funcional (hexagonal + event-sourced)

### 4.1 Capas

1. **Canvas Engine (UI visual)**
   - Grafo interactivo, zoom semántico/causal, overlays de salud narrativa.
2. **Narrative Runtime**
   - Motor de reglas, propagación causal, simulación temporal y de variantes.
3. **Validation Kernel**
   - Coherencia lógica/dramática/psicológica/mundo/tema.
4. **Critic Engine**
   - Diagnósticos, severidad, explicación causal, propuesta de reparación.
5. **Persistence & Versioning**
   - Event sourcing + snapshots + branching narrativo.
6. **AI Assist (no conversacional)**
   - Sugerencia estructural, detección de patrones, ranking de hipótesis narrativas.

### 4.2 Flujo de ejecución

1. Usuario edita nodo/arista.
2. Se emite evento (`NodeUpdated`, `EdgeRemoved`, etc.).
3. Runtime recalcula subgrafo afectado (propagación incremental).
4. Validation Kernel evalúa reglas duras.
5. Critic Engine agrega alertas/penalizaciones.
6. UI renderiza diffs, impactos y deuda narrativa.

---

## 5) Reglas duras y sistema de penalización

## 5.1 Reglas mínimas

- **R1 Causalidad**: todo payoff debe tener setup trazable.
- **R2 Costo**: todo avance de alto impacto requiere costo narrativo > umbral.
- **R3 Irreversibilidad**: decisiones irreversibles no pueden revertirse sin evento de reparación equivalente o mayor costo.
- **R4 Coherencia psicológica**: cambios de estado de personaje requieren cadena causal válida.
- **R5 Coherencia de mundo**: eventos deben respetar reglas explícitas/implícitas o registrarse como ruptura consciente.
- **R6 No deus ex machina**: resolución crítica no puede originarse en nodo no preparado.
- **R7 Promesa-pago**: setups críticos no pagados al cierre de arco generan deuda severa.

## 5.2 Fórmula de score de salud narrativa

```text
NarrativeHealth = 100
  - Σ(violaciones * severidad * peso_contextual)
  - Σ(deuda_setup_payoff)
  - Σ(inconsistencia_psicológica)
  - Σ(ruido_complejidad)
  + Σ(reparaciones_validadas)
```

Bandas:
- 85–100: estable
- 70–84: frágil
- 50–69: crítico
- <50: inválido para producción

---

## 6) Bibliotecas activas (módulos críticos)

1. **Characters Library**
   - Rasgos, contradicciones, desgaste, coherencia de motivación.
2. **Structure Library**
   - Plantillas (3 actos, 5 actos, héroe, Kishōtenketsu, modular, fracturada, etc.)
3. **Worldbuilding Library**
   - Reglas físicas/sociales/políticas/técnicas y excepciones.
4. **Theme & Subtext Library**
   - Tensión temática, redundancia semántica, coherencia simbólica.

Cada biblioteca puede: alertar, bloquear, penalizar, invalidar.

---

## 7) Operaciones de usuario (con costo)

Operaciones permitidas:
- agregar, eliminar, duplicar, mover, fusionar, aislar, congelar, versionar, comparar.

Política:
- Toda operación crea evento auditable.
- Operaciones destructivas requieren simulación previa de impacto.
- Reversibilidad solo si `irreversibility_level` lo permite.

---

## 8) Zoom semántico y causal

- **Nivel 0**: Obra completa (mapa de actos/arcos).
- **Nivel 1**: Acto/arco (dependencias críticas).
- **Nivel 2**: Escena/conflicto (transiciones y costos).
- **Nivel 3**: Estado interno de nodo (historial + predicados).

Invariantes:
- No pérdida de contexto entre niveles.
- Mismas métricas agregadas/desagregadas.

---

## 9) Simulación narrativa

Tipos de simulación:

1. **Stress test estructural**: quita nodos clave y mide colapso.
2. **Monte Carlo causal**: evalúa robustez bajo variaciones de decisiones.
3. **Latency simulation**: efecto de eventos tardíos/tempranos.
4. **Contradiction injection**: introduce contradicción controlada para evaluar resiliencia.

Salida:
- matriz de fragilidad, rutas de colapso, nodos de alto apalancamiento, costo mínimo de reparación.

---

## 10) Detección crítica implacable

El Critic Engine debe detectar y explicar:

- huecos argumentales
- contradicciones internas
- rupturas de causalidad
- incoherencia psicológica
- violaciones del mundo
- cierre prematuro de arcos
- promesas incumplidas
- coincidencias permisivas
- sobreexplicación
- ausencia de costo / desgaste

Formato de diagnóstico:

```json
{
  "id": "D-1021",
  "type": "DEUS_EX_MACHINA",
  "severity": "HIGH",
  "nodes": ["scene-44", "arc-2"],
  "why": "Resolución crítica sin setup trazable",
  "evidence_path": ["scene-12", "scene-21", "scene-44"],
  "repair_options": [
    "insertar setup previo en acto 1",
    "aumentar costo de resolución",
    "convertir en ruptura artística registrada"
  ],
  "systemic_cost": 0.71
}
```

---

## 11) Comparativa de plataformas (viabilidad)

| Plataforma | Fortaleza | Debilidad para SNVC | Veredicto |
|---|---|---|---|
| n8n | Orquestación de flujos y automatización | No es motor de grafo visual narrativo de alta interacción | Útil como integración backend/eventos |
| Figma | Excelente interacción y colaboración visual | Sin runtime causal duro ni validación ontológica narrativa | Útil para prototipado UX |
| Miro | Pizarra flexible y colaboración | Semántica débil, sin motor de reglas/penalización nativo | Útil para ideación temprana |
| Freepik Spaces | Espacio visual rápido | No orientado a causalidad estructural formal | Uso periférico creativo |
| Motores de grafos (React Flow, Cytoscape, yFiles) | Base sólida para nodos/aristas interactivos | Requieren construir runtime narrativo encima | Base recomendada para implementación |
| No-code/low-code general | Acelera CRUD e integraciones | Insuficiente para simulación causal fuerte y invalidación | Complemento, no núcleo |

Conclusión: construir núcleo propio (runtime + validación + crítica) y usar herramientas existentes para UI e integración.

---

## 12) Arquitectura técnica recomendada (implementable)

## 12.1 Stack sugerido

- Frontend: **TypeScript + React + React Flow**
- Cálculo grafo: **Rust (WASM) o TypeScript worker-based** para propagación incremental
- Persistencia: **PostgreSQL + Event Store** (o Kafka + snapshots en PG)
- Motor de reglas: **Datalog-like o DSL propia**
- Búsqueda/analítica: **OpenSearch/ClickHouse**
- Colaboración en tiempo real: **CRDT (Yjs/Automerge)**

## 12.2 Esquema mínimo de eventos

- `NodeCreated`
- `NodeUpdated`
- `NodeInvalidated`
- `EdgeCreated`
- `EdgeRemoved`
- `RuleBroken`
- `ArtisticBreakRegistered`
- `SimulationExecuted`
- `VariantBranched`
- `VariantMerged`

---

## 13) DSL de reglas narrativas (ejemplo)

```dsl
RULE NoDeusEx
WHEN Scene.resolution == "critical"
AND NOT EXISTS SetupEdge(type=PAYS_OFF, to=Scene.id, depth<=3)
THEN VIOLATION("DEUS_EX_MACHINA", severity=HIGH, cost=0.8)
```

```dsl
RULE CharacterShiftRequiresCause
WHEN Character.state_change.magnitude > 0.6
AND NOT EXISTS Edge(type=CAUSES, to=Character.id, window<=2_scenes)
THEN VIOLATION("PSYCHOLOGICAL_INCOHERENCE", severity=HIGH, cost=0.7)
```

---

## 14) Roadmap de implementación

### Fase 0 — Fundaciones (4–6 semanas)
- modelo de nodos/aristas + contrato obligatorio
- editor de grafo básico + persistencia
- validaciones base (R1–R4)

### Fase 1 — Propagación y crítica (6–8 semanas)
- runtime incremental
- critic engine con diagnósticos explicables
- score de salud + overlays visuales

### Fase 2 — Simulación y variantes (6–10 semanas)
- stress tests + Monte Carlo causal
- branching/merge narrativo
- reportes de fragilidad

### Fase 3 — Profesionalización (8–12 semanas)
- colaboración multiusuario (CRDT)
- bibliotecas activas completas
- exportes a formatos de producción (cine/cómic/juego)

---

## 15) KPIs de éxito

- % de violaciones detectadas antes de producción
- tiempo medio de reparación estructural
- reducción de inconsistencias por iteración
- trazabilidad setup→payoff
- estabilidad de score de salud por versión

---

## 16) Riesgos y mitigaciones

- **Sobrecarga cognitiva visual** → capas de complejidad y filtros adaptativos.
- **Falsos positivos de crítica** → tuning por proyecto y explicación trazable.
- **Costo computacional en grafos grandes** → recalculo incremental por subgrafo + cache.
- **Resistencia creativa a reglas** → modo “ruptura consciente” con costo explícito, no bloqueo total.

---

## 17) Entregable de especificación formal

Este documento define:

- el núcleo ontológico (qué existe y qué no),
- el núcleo operativo (cómo cambia),
- el núcleo crítico (cómo invalida),
- y la ruta de implementación real.

No prescribe estilo narrativo; prescribe responsabilidad causal, costo y transformación verificable.
