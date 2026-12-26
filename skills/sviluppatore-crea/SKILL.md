---
name: sviluppatore-crea
description: Parte interna di sviluppatore, non chiamarla da sola: crea una nuova capacità (skill o plugin) se non ne esiste una adatta, riusando skill-creator.
---

# Sviluppatore: crea capacità

Parte interna di `sviluppatore`: la chiama lei, l'utente no. Usala solo se `sviluppatore-cerca` non ha trovato nulla di adatto e l'utente ha detto sì.

1. Parti dagli spunti utili trovati da `sviluppatore-cerca`, se ce ne sono. Riassumi in 3 righe cosa creerai e chiedi conferma.
2. Skill: usa la skill `skill-creator`. Plugin: usa `create-cowork-plugin`.
   Per esempi di struttura puoi consultare Everything Claude Code (github.com/affaan-m/ECC, MIT) come riferimento: non copiare file interi. Se riprendi del testo, mantieni l'avviso di copyright e la licenza MIT e dillo.
3. Tieni la capacità autonoma e breve, in italiano.
4. Provala con un caso reale prima di consegnarla.
5. Opzionale: se il plugin `egm` è installato, chiedi a `/egm` di rileggere il piano e la bozza e riportami i punti trovati. Se non c'è, salta il passo e dillo in una riga.
6. Prima di consegnarla, scansionala con SkillSpector (vedi `sviluppatore`) e mostrami il risultato.
7. Non installare né collegare nulla senza il mio ok. Chiavi e password le inserisco io.
8. Dì in una riga cosa non hai verificato.
