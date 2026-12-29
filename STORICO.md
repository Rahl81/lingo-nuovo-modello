# Storico del nuovo modello di Lingo

Gli orari sono italiani, 29 dicembre 2026.

## L'idea
Ho chiesto un Lingo più realistico, di forma umanoide, con giunture vere, viso dettagliato, occhi azzurri e una rete neurale viva. Il Lingo di sempre resta quello di base: i nuovi modelli sono in più e si scaricano se si vuole. In futuro voglio poter scegliere tra più modelli.

## Le tappe
1. **Scelte iniziali.** Proporzioni semi adulte. Avevo scelto il 3D in tempo reale, poi ho cambiato: animazioni preparate prima e salvate come immagini trasparenti, senza Qt Quick 3D per via della licenza.
2. **Primo modello, lingo-3d 1.0.0.** Robot costruito con Blender, 13 movenze. Approvato con "Va bene così".
3. **Secondo modello, più umano.** Ho creato con Gemini immagini della versione femminile e di quella maschile. Cartelle `immagini/01-corpo` e `02-viso`.
4. **Prova 3D femminile.** Il viso sembrava una bambola e non mi è piaciuto. Si è passati a usare le mie immagini di Gemini.
5. **Donna di 1,75 m.** Ho chiesto proporzioni umane rispetto ai miei sfondi. Cartella `immagini/05-sfondi`.
6. **Movenze e camminata.** Fogli di giunture e movimenti (`03-giunture`, `04-movenze`). Ho fatto correggere i contorni bianchi sulla mano e il sedere deformato nella camminata (`06-difetti-segnalati`).
7. **lingo-androide-f 0.9.0.** 7 movenze: fermo, cammina a sinistra e a destra, saluta, contenta, parla, indica. Firma Rahl81.
8. **Lingo 2.0.5.** Il pacchetto si installa da "Aggiungi da un file".
9. **Grandezza.** Nella 2.0.5 la figura è troppo piccola. Ho scelto la terza misura, circa 1,75 m (`prove/grandezza-nella-stanza.png`). Entra nella 2.0.6-Beta.

## Da fare
- Ingrandire la figura nel programma (2.0.6-Beta).
- Movenze mancanti: pensa, digita, si siede, si accovaccia, si stira, guarda.
- Ritocco alla schiena nella camminata. I ritagli di lavoro della camminata sono andati persi e andrebbero rifatti.
- La testa è un po' più piccola che nell'immagine originale (circa 7%).
- Modello maschile.
