# Timeline Editor for GSAP

Fork di [Timeline Editor for GSAP](https://gsap-editor.dymytrii.dev/) di Dymytrii Ishchuk ([gsap-editor.dymytrii.dev](https://gsap-editor.dymytrii.dev/)).

Editor visivo per costruire timeline GSAP: keyframe, anteprima e codice esportato, senza scrivere a mano la sequenza. Questo fork estende l’editor originale con pin multipli, sezioni, label, layer aggiuntivi e un’anteprima HTML allineata allo stage.

<img width="1466" height="777" alt="Screenshot dell'editor originale" src="https://github.com/user-attachments/assets/b709b603-2513-4060-8e9b-01a2891a680c" />

## Funzioni dell'editor originale

- Timeline visiva, con zoom.
- Keyframe: aggiunta, modifica, eliminazione, trascinamento e resize di posizione e durata.
- Più transform per keyframe: move, scale, rotate, skew, opacity, filtri CSS.
- Layer multipli (forma, testo, immagine) con selettore CSS per l’export.
- Anteprima live, play, pausa, loop e yo-yo.
- Modalità scroll con scrub e export ScrollTrigger.
- Import ed export JSON del progetto.
- Generazione del codice GSAP.

## Aggiunte in questo fork

### Scroll e pin

- **Blocca in scroll** su più layer insieme. Ogni layer pin è una sezione a tutta altezza: resta ferma mentre scorri e i suoi keyframe seguono lo scroll. I pin si susseguono uno dopo l’altro.
- **Sezione.** Contenitore in cui metti i layer già creati (forma, testo, immagine e gli altri tipi). Con **Blocca sezione** condividono un solo pin e lo stesso scroller-end del progetto. Senza pin, il gruppo resta nel flusso.
- **ScrollTrigger proprio** per un layer: start, end, lunghezza dello scroll e selettore CSS del trigger. Il selettore vuoto usa il layer stesso.
- **Animazione a tempo** in un progetto scroll: il layer parte da solo (anche in loop e yo-yo) e non è legato allo scrub.
- **Preview qui** e export HTML ripetono pin, scrub e animazioni dello stage.
- **Playhead e scroll collegati.** Scorrendo l’anteprima, la barra verticale del tempo segue il tratto in cui ti trovi. Trascinando la barra, l’anteprima scorre fino al punto corrispondente.
- **Apri demo** nel menu Progetto: tre layer (Rosso, Blu, Verde) già bloccati in scroll, senza sostituire le altre timeline.

### Timeline e keyframe

- **Label GSAP** sulla timeline: si aggiungono, si rinominano, si trascinano e finiscono nell’export con `addLabel`.
- **Opzioni tween GSAP** nel keyframe (sezione chiusa di default): ease, stagger, repeat, yoyo e le proprietà extra (autoAlpha, transformOrigin, drawSVG, morphSVG, motionPath, css, scramble, physics, scrollTo, flip e le altre già in elenco nei tipi di transform).
- **Rotellina del mouse** sugli input numerici di Edit Keyframe, Stato iniziale e Stile. Shift moltiplica il passo per 10. I valori relativi (`+=`, `-=`) e le unità (`px`, `%`) restano.
- Layer in sidebar **richiudibili**. Stile, duplica ed elimina stanno sotto il nome, anche da chiusi.

### Layer

- Forme: quadrato, cerchio, triangolo, **stella** a cinque punte, più le icone heart, bell, menu e audio.
- Immagine con **slider di larghezza**.
- Layer **SVG**, **Codice** (HTML e script), **Pixi** e **modello 3D**.
- **Stile** del layer: colore, tipografia, ombre, bordo, outline, opacità, filtri e CSS aggiuntivo.
- Stato iniziale distinto dai keyframe.
- Move X e Y dello stage coincidono con **Preview qui** (il nome del layer non sposta la forma).

## Uso

```bash
npm run dev      # sviluppo
npm run build    # build di produzione
npm start        # serve la build su http://localhost:3000
npm run test     # test sui tween (richiede vitest)
```

- Solo desktop: sotto il breakpoint `lg` compare “Desktop App Only”.
- Le timeline restano nel `localStorage` del browser. Esporta il JSON come copia di sicurezza.
- Marker di scroll in anteprima: `NEXT_PUBLIC_SHOW_SCROLL_MARKERS=true`. In development i marker sono attivi di default.

## Limiti

- L’altezza visiva di una sezione pin è sempre quella dello scroller (`100cqh`). Lo scroller-end è un valore del progetto, condiviso.
- Un layer è un elemento animato. Più oggetti nello stesso blocco di scroll stanno in una Sezione, oppure dentro un layer Codice o Pixi.
- In modalità scroll, play e pausa della timeline non guidano lo scrub: il tempo segue lo scroll, salvo i layer con animazione a tempo.

## Licenza

MIT. Vedi `LICENSE`. L’editor originale è di Dymytrii Ishchuk: [gsap-editor.dymytrii.dev](https://gsap-editor.dymytrii.dev/).
