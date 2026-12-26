# sviluppatore-skills

Quattro skill per Claude, in italiano, che scrivono prompt e trovano o creano nuove capacità (skill, plugin, MCP, API).

## Le skill

| Skill | Cosa fa |
|---|---|
| `sviluppatore` | Unica skill da chiamare. Capisce cosa serve e smista in automatico tra prompt e nuova capacità. Se l'idea è vaga usa `grilling`. |
| `sviluppatore-prompt` | Parte interna. Scrive o migliora un prompt con `prompt-optimizer`; per strumenti specifici prova `prompt-master`. Consegna un solo prompt finito. |
| `sviluppatore-cerca` | Parte interna. Cerca una capacità esistente in 5 fonti in sequenza (le tue skill e connettori, Composio, cataloghi, API pubbliche, `claude-code-setup`) e propone le 5 migliori. |
| `sviluppatore-crea` | Parte interna. Se non esiste nulla di adatto, e solo con il tuo ok, crea la capacità con `skill-creator` o `create-cowork-plugin`. |

## Installazione

```
/plugin marketplace add Govi1980/Sviluppatore
/plugin install sviluppatore@sviluppatore
```

## Come si usano

1. Questa cartella è un plugin (`.claude-plugin/plugin.json` + `skills/`). Non ancora installato né pubblicato. Le skill compaiono come `sviluppatore:sviluppatore` ecc.
2. Chiama solo `sviluppatore`: di' che vuoi un prompt o una nuova capacità. Le altre tre le usa lei.
3. Regole fisse: non installa né collega nulla senza il tuo ok; password e chiavi API le inserisci solo tu; se mancano elementi, chiede.

## Cosa non è ancora verificato

- **SkillSpector** (scanner di skill NVIDIA): non installato. Le skill lo citano per scansionare prima di installare o rilasciare; serve il tuo ok per installarlo.
- **prompt-master** (github.com/nidhinjs/prompt-master): non verificato.
- **grilling** e **claude-code-setup**: da verificare che siano disponibili e facciano quanto descritto.
- I casi di prova ("prompt" e "nuova capacità") dopo l'ultima modifica non sono ancora stati eseguiti.
- Il mod del pannello laterale non è incluso: non è stato trovato nei file del progetto.
