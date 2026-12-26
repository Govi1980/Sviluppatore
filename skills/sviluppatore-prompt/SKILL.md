---
name: sviluppatore-prompt
description: Parte interna di sviluppatore, non chiamarla da sola: scrive o migliora un prompt riusando prompt-optimizer e, per strumenti specifici, prompt-master.
---

# Sviluppatore: prompt

Parte interna di `sviluppatore`: la chiama lei, l'utente no.

Non riscrivere la logica: usa skill che esistono (strumento Skill).

1. Se manca lo scopo, chi lo userà o il formato atteso, usa la skill `grilling` ("grill me"): domande una alla volta finché è chiaro. Se manca solo un dettaglio, una domanda breve basta.
2. Prompt per una chat: usa `prompt-optimizer`.
3. Prompt per uno strumento preciso (Cursor, Claude Code, Midjourney, ecc.): se `prompt-master` (github.com/nidhinjs/prompt-master) è disponibile, usalo. Se non lo è, dimmelo: proponi l'installazione solo dopo la scansione SkillSpector e con il mio ok.
4. Consegna un solo prompt finito, copiabile, in italiano.
5. Dì in una riga cosa hai assunto e non verificato.
