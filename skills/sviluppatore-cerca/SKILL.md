---
name: sviluppatore-cerca
description: Parte interna di sviluppatore, non chiamarla da sola: cerca una capacità esistente (skill, plugin, MCP, API) prima di crearne una.
---

# Sviluppatore: cerca capacità

Parte interna di `sviluppatore`: la chiama lei, l'utente no. Fa da coordinatore: interroga le fonti una dopo l'altra, poi sceglie le migliori. Non riscrivere la ricerca: usa gli strumenti che esistono.

1. Se non è chiaro cosa deve poter fare la capacità, chiedimelo.
2. Interroga le fonti in quest'ordine, annotando per ognuna cosa trovi:
   1. Cosa ho già: skill e connettori attivi (`ListSkills`, `ListConnectors`).
   2. Composio: `COMPOSIO_SEARCH_TOOLS` e `COMPOSIO_SEARCH_SKILLS`. Non collegare app e non lanciare azioni a pagamento senza il mio ok.
   3. Cataloghi: skill `find-skills` e `SearchSkills`, `SearchPlugins`, `SearchMcpRegistry`; skills.sh (skill per agenti); CLI-Hub di CLI-Anything (clianything.cc, CLI per usare programmi); github.com/anthropics/skills; github.com/anthropics/claude-plugins-official (solo plugin di Anthropic, non tutti i plugin).
   4. API: elenco github.com/public-apis/public-apis e ricerca web.
   5. Everything Claude Code (ECC, github.com/affaan-m/ECC, licenza MIT): raccolta di agenti, skill, comandi e hook per Claude Code. Consultala come fonte di idee e candidati, non copiarla nel plugin e non installarla. Se un candidato è lì, citalo con il link; l'installazione vale solo con il mio ok e dopo SkillSpector. Gli hook eseguono comandi: leggili prima di proporli.
   6. Solo se la capacità serve a un progetto di codice: `claude-code-setup` (`claude-automation-recommender`).
3. Confronta i risultati, scarta i doppioni e scegli le 5 migliori.
4. Per ognuna scrivi: nome, fonte, cosa fa, perché è adatta, costo se c'è, e cosa non hai verificato (fonte, sicurezza, manutenzione).
5. Prima di proporre di installare una skill, scansionala con SkillSpector (vedi `sviluppatore`).
6. Non installare né collegare nulla: aspetta il mio ok. Chiavi e password le inserisco io.
7. Se nessuna è adatta, dillo. Elenca ciò che hai trovato e può servire a crearla (parti, idee, esempi) e proponi `sviluppatore-crea` portandoteli dietro.
