Phase H — io_contract
Doel van deze fase

Phase H legt het formele contract vast tussen gebruiker en agent:
wat komt erin, wat gaat eruit, en in welke structuur. Dit is essentieel voor:

CLI- en Gradio-implementaties,

machine-naar-machine interactie,

valideerbaarheid en foutafhandeling,

downstream automatisering.

Binnen Phase H zijn er twee primaire attributen met keuzeruimte:

input_type

output_format

De JSON option-list documenten input_type.json en output_format.json, zijn gevuld conform het eerder vastgestelde canonieke schema.