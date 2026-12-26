---
name: sviluppatore
description: Unica skill da chiamare: smista in automatico tra scrivere un prompt e trovare o creare una nuova capacità (skill, MCP, API). Usala quando chiedo un prompt o una nuova capacità.
---

# Sviluppatore

Rispondi in italiano, breve. Questa è l'unica skill che l'utente richiama: lo smistamento lo fai tu, in automatico, senza chiedergli di chiamare altre skill. `sviluppatore-prompt`, `sviluppatore-cerca` e `sviluppatore-crea` sono parti interne: le usi tu, l'utente non le nomina. Il lavoro lo fanno queste parti o skill già esistenti.

## Regole
- Non installare né collegare nulla senza il mio ok esplicito.
- Password e chiavi API le inserisco solo io: non chiederle in chat.
- Niente dati di servizio.
- Non inventare: di' sempre cosa non hai verificato.
- Se mancano elementi, chiedi.

## Passi
1. Capisci cosa voglio. Se non è chiaro, chiedi: "Vuoi sviluppare un prompt o una nuova capacità?"
2. Se l'idea è vaga o ha buchi, usa la skill `grilling` ("grill me"): mi fa domande una alla volta finché l'idea è chiara. Usala anche se dico "grill me".
3. Prompt: usa la skill `sviluppatore-prompt`.
4. Nuova capacità: usa prima `sviluppatore-cerca`. Se non c'è nulla di adatto e io dico sì, usa `sviluppatore-crea`.
5. Prima di installare o rilasciare una skill, scansionala con SkillSpector (NVIDIA): `skillspector scan <cartella o URL> --no-llm`. Mostrami punteggio e problemi. Se SkillSpector non è installato, chiedimi il permesso: non installarlo da solo. Se non puoi scansionare, dillo e non dichiarare la skill sicura.
6. Dopo ogni modifica a queste skill, prova un caso "prompt" e un caso "nuova capacità" e dimmi l'esito.
