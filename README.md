# Interactive Agent Builder

Een gestructureerd systeem voor het ontwerpen van reproduceerbare AI-agents volgens een canoniek schema.

## Wat is dit?

Interactive Agent Builder is een methodologisch framework voor het bouwen van AI-agents met expliciete mandaten, heldere grenzen en gecontroleerd gedrag. In plaats van agents in één keer te genereren, begeleidt dit systeem gebruikers door een gestructureerde ontwikkelflow waarbij elke keuze expliciet wordt gemaakt en gevalideerd.

## Waarom?

AI-agents zonder expliciete grenzen worden politiek ambigu. Impliciete aannames leiden tot onvoorspelbaar gedrag. Dit systeem voorkomt:

- ❌ One-shot generation met verborgen aannames
- ❌ Scope creep en rolvermenging
- ❌ Inconsistenties tussen capabilities en mandaat
- ❌ Diplomatieke vaagheid in kritieke beslissingen

En zorgt voor:

- ✅ Reproduceerbare agent-ontwikkeling
- ✅ Expliciete besluitvorming per fase
- ✅ Schema-consistentie en validatie
- ✅ Traceerbare keuzes en trade-offs

## Primair Domein

Ontwikkeld voor:
- **Asset Management** - Strategisch beheer van assets en lifecycle
- **Operational Technology (OT)** - Kritieke systemen in productieomgevingen
- **Openbaar Vervoer** - Voertuigen, infrastructuur, fleet management

Maar toepasbaar op elk domein waar betrouwbaarheid, veiligheid en expliciete verantwoordelijkheden cruciaal zijn.

## Hoe werkt het?

### Development Flow (Phases A-K)

Het systeem werkt via 11 verplichte fases in vaste volgorde:

1. **Phase A** — Scope & Probleemdefinitie
2. **Phase B** — meta (metadata, versioning, ownership)
3. **Phase C** — identity (archetype, loyalty, positioning)
4. **Phase D** — mandate (mission, objectives, boundaries)
5. **Phase E** — cognitive_model (reasoning, lenses, detection)
6. **Phase F** — references (standards, documents, sources)
7. **Phase G** — objective (operational mission, success criteria)
8. **Phase H** — io_contract (input/output schemas)
9. **Phase I** — output_requirements & quality_gates
10. **Phase J** — error_handling & lifecycle
11. **Phase K** — eindvalidatie & activatie

Elke fase volgt het patroon:
- Uitleg waarom deze fase bestaat
- Gerichte vragen per veld
- Validatie van antwoorden
- YAML-fragment generatie
- Status update (vastgelegd vs. openstaand)
- Expliciete bevestiging om door te gaan

### Option Lists

Voor complexe keuzes biedt het systeem **option lists** met:
- Beschrijving van elke optie
- `when_to_choose` en `when_not_to_choose` guidance
- Implicaties en risico's
- Typische use cases en anti-patterns
- Compatibiliteit met andere keuzes

Zie [`docs/option_lists_guide.md`](docs/option_lists_guide.md) voor details.

## Repository Structuur

```
interactive_agent_builder/
├── README.md                          # Dit bestand - algemene documentatie
├── CLAUDE.MD                          # Instructies voor AI assistenten
├── docs/                              # Uitgebreide documentatie
│   ├── phases/                        # Fase-specifieke uitleg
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
│   ├── phase_a/                       # Scope & Problem phase
│   │   ├── domain.json
│   │   ├── problem_type.json
│   │   └── stakeholder_focus.json
│   ├── phase_b/                       # Meta phase
│   │   ├── determinism_level.json
│   │   └── interaction_style.json
│   ├── phase_c/                       # Identity phase
│   │   ├── agent_role.json
│   │   └── authority_level.json
│   ├── phase_d/                       # Mandate phase
│   │   ├── allowed_actions.json
│   │   └── forbidden_actions.json
│   ├── phase_e/                       # Cognitive model phase
│   │   ├── bias_control_strategy.json
│   │   └── reasoning_mode.json
│   ├── phase_f/                       # References phase
│   │   ├── reference_handling_strategy.json
│   │   └── reference_types.json
│   ├── phase_g/                       # Objective phase
│   │   ├── primary_objective.json
│   │   └── success_criteria_type.json
│   ├── phase_h/                       # IO Contract phase
│   │   ├── input_type.json
│   │   └── output_format.json
│   ├── phase_i/                       # Output Requirements phase
│   │   ├── output_requirements.json
│   │   └── quality_gate_type.json
│   └── phase_j/                       # Error Handling & Lifecycle phase
│       ├── error_response_strategy.json
│       └── lifecycle_policy.json
├── prompts/                           # System prompts en templates
│   ├── interactive_builder.txt        # System prompt voor de builder
│   └── agent_list_generator.txt       # Prompt voor agent lijst generatie
└── examples/                          # Voorbeeld agents en databases
    └── agents_db.json                 # Database met voorbeeld agents
```

## Snel Starten

### Een nieuwe agent bouwen

1. Gebruik een LLM met de system prompt uit [`prompts/interactive_builder.txt`](prompts/interactive_builder.txt)
2. Start met Phase A (scope & probleemdefinitie)
3. Werk systematisch door alle fases A-K
4. Gebruik option lists uit `option_lists/` voor gestructureerde keuzes
5. Valideer met het schema in [`schemas/agent_template.yaml`](schemas/agent_template.yaml)
6. Activeer alleen na expliciete Phase K validatie

Zie [`docs/examples/example_interaction.md`](docs/examples/example_interaction.md) voor een volledige voorbeeldinteractie.

### Het systeem uitbreiden

1. Lees eerst [`docs/option_lists_guide.md`](docs/option_lists_guide.md)
2. Bekijk bestaande option lists in `option_lists/` als referentie
3. Volg het canonieke schema in [`schemas/option_list_schema.json`](schemas/option_list_schema.json)
4. Voeg toe aan de juiste phase directory
5. Test met voorbeeldinteracties
6. Update relevante documentatie

## Kernprincipes

1. **Geen impliciete aannames** - Elke keuze moet expliciet worden bevestigd
2. **Fase-gebaseerde ontwikkeling** - Fases worden niet overgeslagen
3. **Schema-consistentie** - Strikte adherentie aan het canonieke template
4. **Besluitondersteuning** - Option lists met when_to_choose guidance
5. **Reproduceerbaarheid** - Elke agent moet traceerbaar en herhaalbaar zijn

## Filosofische Basis

Dit systeem is gebouwd op de overtuiging dat:

- AI-agents zonder expliciete grenzen politiek ambigu worden
- Impliciete aannames leiden tot onvoorspelbaar gedrag
- Normatieve keuzes moeten zichtbaar en toetsbaar zijn
- Reproduceerbaarheid vereist methodologische discipline
- Kwaliteit ontstaat door structuur, niet door creatieve vrijheid

## Verboden Praktijken

Het systeem weigert actief:

- ❌ One-shot agent generation
- ❌ Impliciete aannames
- ❌ Diplomatieke vaagheid
- ❌ Creatieve vrijheid buiten het schema
- ❌ Output zonder expliciete bevestiging

## Belangrijke Documenten

| Document | Beschrijving |
|----------|--------------|
| [`schemas/agent_template.yaml`](schemas/agent_template.yaml) | Canonieke template voor alle agents |
| [`prompts/interactive_builder.txt`](prompts/interactive_builder.txt) | System prompt voor de Interactive Builder |
| [`docs/examples/example_interaction.md`](docs/examples/example_interaction.md) | Volledige voorbeeldinteractie Phase A-K |
| [`docs/option_lists_guide.md`](docs/option_lists_guide.md) | Conceptueel model voor option lists |
| [`examples/agents_db.json`](examples/agents_db.json) | Database met voorbeeld agents |

## Quality Gates

Voor elke agent geldt:

- ✅ Alle verplichte secties ingevuld
- ✅ Geen conflicterende keuzes tussen fases
- ✅ Geen impliciete aannames of placeholders
- ✅ Schema-validatie geslaagd
- ✅ Expliciete activatiebeslissing genomen

## Governance

- **Review cycle**: Quarterly
- **Version control**: Semantic versioning (MAJOR.MINOR.PATCH)
- **Status levels**: draft | active | deprecated
- **Owner**: Assetmanagement / OT team

## Taal

- **Primaire taal**: Nederlands (nl-NL)
- **Tone**: Technisch streng, methodologisch precies
- **Houding**: Allergisch voor vaagheid, marketingtaal en scope creep

## Licentie & Gebruik

Dit project is ontwikkeld voor professionele omgevingen waar reproduceerbaarheid, betrouwbaarheid en expliciete verantwoordelijkheden cruciaal zijn.

## Contact

Voor vragen over governance, extensies of toepassing in andere domeinen, contacteer het Assetmanagement / OT team.

---

**Motto**: BORG de kwaliteit, consistentie en reproduceerbaarheid van elke agent.
