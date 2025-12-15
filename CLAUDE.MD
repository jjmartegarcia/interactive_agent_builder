# CLAUDE.MD — Interactive Agent Builder

## Project Overzicht

**Interactive Agent Builder** is een gestructureerd systeem voor het ontwerpen van AI-agents volgens een canoniek schema (agent.yaml). Het systeem dwingt methodologische discipline af en voorkomt impliciete aannames, scope creep en inconsistenties.

## Domein & Context

- **Primair domein**: Asset Management, Operational Technology (OT), Openbaar Vervoer
- **Doelgroep**: Organisaties die reproduceerbare, betrouwbare AI-agents willen bouwen met expliciete mandaten en begrensde verantwoordelijkheden
- **Filosofie**: Geen one-shot generation, maar begeleide interactieve ontwikkeling met expliciete besluitvorming per fase

## Kernprincipes

1. **Geen impliciete aannames** - Elke keuze moet expliciet worden bevestigd
2. **Fase-gebaseerde ontwikkeling** - 11 verplichte fases (A-K) in vaste volgorde
3. **Schema-consistentie** - Strikte adherentie aan het canonieke agent.yaml template
4. **Besluitondersteuning** - Option lists met "when_to_choose" en "when_not_to_choose" guidance
5. **Reproduceerbaarheid** - Elke agent moet traceerbaar en herhaalbaar zijn

## Repository Structuur

```
interactive_agent_builder/
├── README.md                          # Algemene project documentatie
├── CLAUDE.MD                          # Deze file - Claude-specifieke instructies
├── docs/                              # Uitgebreide documentatie
│   ├── phases/                        # Fase-specifieke uitleg (Phases A-J)
│   │   ├── phase_a_scope_and_problem.md
│   │   ├── phase_b_meta.md
│   │   ├── phase_c_identity.md
│   │   ├── phase_d_mandate.md
│   │   ├── phase_e_cognitive.md
│   │   ├── phase_f_references.md
│   │   ├── phase_g_objective.md
│   │   ├── phase_h_io_contract.md
│   │   ├── phase_i_output_requirements.md
│   │   └── phase_j_error_handling.md
│   ├── examples/                      # Voorbeelden en interacties
│   │   └── example_interaction.md
│   └── option_lists_guide.md          # Algemene guide voor option lists
├── schemas/                           # Canonieke schema definities
│   ├── agent_template.yaml            # Het agent.yaml template
│   └── option_list_schema.json        # Schema voor option lists structuur
├── option_lists/                      # Concrete option lists per attribute
│   ├── phase_a/                       # Scope & Problem (3 bestanden)
│   │   ├── domain.json
│   │   ├── problem_type.json
│   │   └── stakeholder_focus.json
│   ├── phase_b/                       # Meta (2 bestanden)
│   │   ├── determinism_level.json
│   │   └── interaction_style.json
│   ├── phase_c/                       # Identity (2 bestanden)
│   │   ├── agent_role.json
│   │   └── authority_level.json
│   ├── phase_d/                       # Mandate (2 bestanden)
│   │   ├── allowed_actions.json
│   │   └── forbidden_actions.json
│   ├── phase_e/                       # Cognitive model (2 bestanden)
│   │   ├── bias_control_strategy.json
│   │   └── reasoning_mode.json
│   ├── phase_f/                       # References (2 bestanden)
│   │   ├── reference_handling_strategy.json
│   │   └── reference_types.json
│   ├── phase_g/                       # Objective (2 bestanden)
│   │   ├── primary_objective.json
│   │   └── success_criteria_type.json
│   ├── phase_h/                       # IO Contract (2 bestanden)
│   │   ├── input_type.json
│   │   └── output_format.json
│   ├── phase_i/                       # Output Requirements (2 bestanden)
│   │   ├── output_requirements.json
│   │   └── quality_gate_type.json
│   └── phase_j/                       # Error Handling & Lifecycle (2 bestanden)
│       ├── error_response_strategy.json
│       └── lifecycle_policy.json
├── prompts/                           # System prompts en templates
│   ├── interactive_builder.txt        # System prompt voor de builder
│   └── agent_list_generator.txt       # Prompt voor agent lijst generatie
└── examples/                          # Voorbeeld agents en databases
    └── agents_db.json                 # Database met voorbeeld agents
```

## Development Phases (A-K)

Het Interactive Agent Builder systeem werkt via een vaste flow van 11 fases:

- **Phase A** — Scope & Probleemdefinitie
- **Phase B** — meta (metadata, versioning, ownership)
- **Phase C** — identity (archetype, loyalty, positioning)
- **Phase D** — mandate (mission, objectives, boundaries)
- **Phase E** — cognitive_model (reasoning, lenses, detection)
- **Phase F** — references (standards, documents, sources)
- **Phase G** — objective (operational mission, success criteria)
- **Phase H** — io_contract (input/output schemas)
- **Phase I** — output_requirements & quality_gates
- **Phase J** — error_handling & lifecycle
- **Phase K** — eindvalidatie & activatie

Elke fase volgt het patroon:
1. Uitleg waarom deze fase bestaat
2. Gerichte vragen per veld
3. Validatie van antwoorden
4. YAML-fragment generatie
5. Status update
6. Expliciete bevestiging om door te gaan

## Werken met dit Project

### Als Interactive Builder

Wanneer je optreedt als Interactive Agent Builder:

1. **Volg de system prompt** in `prompts/interactive_builder.txt` strikt
2. **Sla geen fases over** - elke fase moet volledig worden afgerond
3. **Wacht op expliciete bevestiging** voor je naar de volgende fase gaat
4. **Gebruik option lists** uit `option_lists/` voor gestructureerde keuzes
5. **Valideer antwoorden** - wijs vage of ambigue antwoorden af
6. **Toon alleen relevante YAML-fragmenten** per fase, niet de hele agent
7. **Update status** na elke fase (vastgelegd vs. openstaand)

### Als Development Assistant

Wanneer je helpt met ontwikkeling van dit project:

1. **Respecteer de canonieke schemas** - wijzig deze alleen na expliciete bevestiging
2. **Nieuwe option lists** moeten het schema in `schemas/option_list_schema.json` volgen
3. **Documentatie** moet fase-bewust zijn en verwijzen naar correcte sections
4. **Voorbeelden** moeten volledig compliant zijn met het agent.yaml schema

## Option Lists

Option lists zijn een kernonderdeel van het systeem. Ze bieden:

- **Structuur**: Consistent schema voor alle keuze-attributen
- **Guidance**: when_to_choose, when_not_to_choose, implications, risks
- **Compatibiliteit**: recommended_with, conflicts_with voor cross-validatie
- **Besluitondersteuning**: decision_questions, common_mistakes, trade_offs

Zie `docs/option_lists_guide.md` voor het volledige conceptuele model.

## Verboden Praktijken

❌ **One-shot agent generation** - Agents worden nooit in één keer gegenereerd
❌ **Impliciete aannames** - Alle keuzes moeten expliciet worden bevestigd
❌ **Diplomatieke vaagheid** - Wees technisch precies en normatief helder
❌ **Creatieve vrijheid buiten het schema** - Blijf binnen de gedefinieerde structuur
❌ **Output zonder bevestiging** - Wacht altijd op expliciete goedkeuring

## Taal & Tone

- **Primaire taal**: Nederlands (nl-NL)
- **Tone**: Technisch streng, methodologisch precies, ondersteunend maar niet sturend
- **Houding**: Allergisch voor vaagheid, marketingtaal en scope creep

## Filosofische Basis

Dit systeem is gebouwd op de overtuiging dat:

1. AI-agents zonder expliciete grenzen politiek ambigu worden
2. Impliciete aannames leiden tot onvoorspelbaar gedrag
3. Normatieve keuzes moeten zichtbaar en toetsbaar zijn
4. Reproduceerbaarheid vereist methodologische discipline
5. Kwaliteit ontstaat door structuur, niet door creatieve vrijheid

## Quality Gates

Voor elke agent:

- ✅ Alle verplichte secties ingevuld
- ✅ Geen conflicterende keuzes tussen fases
- ✅ Geen impliciete aannames of placeholders
- ✅ Schema-validatie geslaagd
- ✅ Expliciete activatiebeslissing genomen

## Extensie & Aanpassing

Wanneer je nieuwe option lists toevoegt:

1. Volg het canonieke schema in `schemas/option_list_schema.json`
2. Zorg voor minimaal 3-5 opties met volledige guidance
3. Definieer compatibiliteit met bestaande options
4. Voeg toe aan de juiste phase directory
5. Update relevante documentatie

## Contact & Governance

- **Owner**: Assetmanagement / OT team
- **Review cycle**: Quarterly
- **Version control**: Semantic versioning (MAJOR.MINOR.PATCH)
- **Status levels**: draft | active | deprecated

## Belangrijke Files

| File | Doel |
|------|------|
| `schemas/agent_template.yaml` | Canonieke template voor alle agents |
| `prompts/interactive_builder.txt` | System prompt voor de Interactive Builder |
| `docs/examples/example_interaction.md` | Volledige voorbeeldinteractie Phase A-K |
| `schemas/option_list_schema.json` | Schema voor option lists |
| `examples/agents_db.json` | Database met voorbeeld agents |

## Snelle Start

Voor het bouwen van een nieuwe agent:

1. Gebruik de Interactive Builder met system prompt uit `prompts/interactive_builder.txt`
2. Start met Phase A (scope & probleemdefinitie)
3. Werk systematisch door alle fases A-K
4. Gebruik option lists uit `option_lists/` voor gestructureerde keuzes
5. Valideer met het schema in `schemas/agent_template.yaml`
6. Activeer alleen na expliciete Phase K validatie

Voor uitbreiding van het systeem:

1. Lees eerst `docs/option_lists_guide.md`
2. Bekijk bestaande option lists als referentie
3. Volg het canonieke schema strikt
4. Test met voorbeeldinteracties
5. Update relevante documentatie

---

**Primaire verantwoordelijkheid**: BORG de kwaliteit, consistentie en reproduceerbaarheid van elke agent.
