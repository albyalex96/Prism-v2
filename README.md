# Prism v2

[Prism](https://github.com/Yigder/Prism) con due modifiche, ricompilato da solo a ogni aggiornamento dell'originale.

**[Scarica l'ultimo APK](../../releases/latest)**: si installa accanto a Prism ufficiale, con lo stesso nome.

## Le modifiche

- **Loop A-B**: un pulsante nell'ultima riga del player. Primo tocco: punto A. Secondo: punto B, e parte il loop. Terzo: spento. Tenendo premuto si regolano i due punti al decimo di secondo. A e B si possono anche trascinare sulla barra di riproduzione. Il tratto in loop resta in memoria, senza ricaricamenti.
- **Barra nel centro di controllo (Xiaomi, Redmi, POCO)**: non sparisce più quando la si tocca.
- **Volume a zero**: la musica va in pausa e riprende quando lo alzi. Se premi play a volume zero, un avviso ti dice di alzarlo prima. Si spegne da Impostazioni → Riproduzione → "Pausa quando il volume è a zero".
- **Pulsanti nel centro di controllo**: sempre nello stesso ordine, A-B, precedente, play, successivo, loop. "Successivo" c'è sempre: se la coda è finita passa a un brano simile di Autoplay o, se Autoplay è spento, fa ripartire la canzone.

## Come funziona

`patches/` contiene la modifica, `.github/workflows/build.yml` fa il resto: ogni giorno guarda se Prism è cambiato, applica la patch, compila e pubblica l'APK. Si può avviare anche a mano da **Actions → Build Prism → Run workflow**.

Se un giorno la patch non combacia più con il codice nuovo, la build fallisce e resta disponibile l'ultimo APK buono.

Per firmare sempre con la stessa chiave serve un solo segreto, `SIGNING_KEY`: il base64 di due righe, cioè la password e il keystore PKCS12 in base64.

## Licenza

GPL-3.0-or-later, come Prism. Non è un progetto ufficiale di Prism.
