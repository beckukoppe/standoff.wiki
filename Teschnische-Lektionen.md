## LLM Commands
- syntax überprüfung mit automatischen retry
- Für Command syntax nur zeichen verwenden, die nicht in geschriebenen Texten vorkommen. `,` oder ´(´ sind ungeeignet, da die llm diese in ihren antworten innerhalb der commands verwendet, selbt wenn man sagt dass sie es nicht soll

## Systhematischer Vorgehen

#### Anforderungen
Vorher festlegen, welche features es geben soll. (es ist viel möglich, alles geht nicht)

#### Code
Tests für die deterministischen Teile des Codes - command parser Fehler sind ärgerlich, weil man nicht erkennt ob llm oder parser versagt hat

__Idee__
- JSON Parser verwenden, um Fehler im Code (eigener Parser) zu vermeiden