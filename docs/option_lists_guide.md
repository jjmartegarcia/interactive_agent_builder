Doel van het option-list schema

Het schema moet:

Opties beschrijven, niet alleen benoemen

Besluitondersteuning bieden (wanneer wel / wanneer niet)

Consistent herbruikbaar zijn over alle agent-fases

Machine-leesbaar én mens-begrijpelijk blijven

Daarom scheiden we:

structuur (dit bericht)

inhoud (volgende stap: fase-specifieke lijsten)

Conceptueel model (hoog niveau)

Elke keuzelijst bestaat uit:

metadata over het attribuut zelf

een set expliciete opties

per optie: uitleg, implicaties, risico’s

optioneel: contra-indicaties, voorbeelden, compatibiliteit

Canoniek JSON-schema — option lists
{
  "attribute": {
    "key": "string",
    "phase": "string",
    "description": "string",
    "decision_intent": "string",
    "required": true,
    "multiple": false
  },
  "options": [
    {
      "value": "string",
      "label": "string",
      "description": "string",
      "when_to_choose": "string",
      "when_not_to_choose": "string",
      "implications": [
        "string"
      ],
      "risks": [
        "string"
      ],
      "typical_use_cases": [
        "string"
      ],
      "anti_patterns": [
        "string"
      ],
      "compatibility": {
        "recommended_with": [
          "string"
        ],
        "conflicts_with": [
          "string"
        ]
      }
    }
  ],
  "selection_guidance": {
    "decision_questions": [
      "string"
    ],
    "common_mistakes": [
      "string"
    ],
    "trade_offs": [
      "string"
    ]
  }
}

Toelichting per hoofdsectie (belangrijk)
attribute

Beschrijft waar deze keuzelijst over gaat.

key
Exacte naam zoals gebruikt in agent.yaml

phase
Verwijzing naar Phase A–K (string, geen enum afdwingen)

decision_intent
Waarom deze keuze bestaat (cruciaal voor UX)

multiple
Ondersteunt zowel single-select als multi-select

options[]

Elke optie is normatief en verklarend, niet alleen beschrijvend.

Belangrijk onderscheid:

description → wat is het

when_to_choose → beslisregel

when_not_to_choose → guardrail

Dit voorkomt:

willekeurige keuzes

“klinkt goed”-selecties

latere inconsistentie

compatibility

Voorbereiding op cross-attribute validatie later.

Voorbeelden:

reasoning_mode ↔ determinism_level

authority_level ↔ allowed_actions

Nog geen logica, alleen kennis vastleggen.

selection_guidance

Deze sectie is expliciet voor interactieve flows.

Hier kan een LLM:

gerichte vragen stellen

twijfel expliciet maken

trade-offs benoemen

Dit sluit direct aan op jouw eis:

“besluitvorming van de gebruiker ondersteunen / bevorderen”

Waarom dit schema bewust niet bevat

❌ geen defaults (te normatief in dit stadium)

❌ geen scoring (komt pas bij validatie)

❌ geen UI-specifieke elementen

❌ geen enums afdwingen (flexibiliteit per agent)

Dit houdt het schema:

canoniek

toekomstvast

LLM-vriendelijk

Wat nu vastligt

Vastgelegd:

Eén globaal JSON-schema voor alle keuzelijsten

Scheiding tussen structuur en inhoud

Ondersteuning voor begeleide besluitvorming

Voorbereiding op validatie & compatibiliteit