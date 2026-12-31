# Nyttårs-Jeopardy

Hele spillet ligger i `index.html`. Det trenger ingen installasjon.

## Legg det på nettet med GitHub Pages

1. Lag et nytt, offentlig repo på GitHub, for eksempel `Jeopardy`.
2. Velg **Add file → Upload files**, last opp `index.html` og trykk **Commit changes**.
3. Gå til **Settings → Pages**. Velg **Deploy from a branch**, `main` og `/ (root)`, og trykk **Save**.
4. Etter et par minutter ligger spillet på `https://evenb03.github.io/Jeopardy/`.

Et offentlig repo betyr at alle kan lese spørsmålene og svarene i koden.

## Spill på flere PC-er

1. Verten åpner spillet, går til **Meny** og trykker **Start deling**.
2. Verten sender lenken eller spillkoden til de andre.
3. De andre åpner lenken, eller skriver koden og trykker **Følg spillet**.

Verten styrer. De andre ser brettet, spørsmålene, klokka og poengene direkte. Svaret sendes først når verten viser det.

Delingen går gjennom to åpne MQTT-tjenere (`broker.emqx.io` og `broker.hivemq.com`). Alle som har koden, kan følge spillet, så ikke legg inn noe privat.
