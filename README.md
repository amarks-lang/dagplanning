# Dagplanning groep 5/6 – De Linde

Dagplanning voor het digibord: vijf dagdia's (ma t/m vr) in De Linde-stijl, met een raadsel op woensdag en een kerstslinger van ingescande kleurplaten.

**Bediening**
- ← → andere dag · 1–5 spring naar een dag · vegen op het digibord werkt ook
- Tik op een les (of ↓ / ↑) om aan te geven waar je bent
- **Ctrl+V** met een printscreen: wordt de plaat bij het verhaal, als dia direct na die dag (alleen die dag zichtbaar)
- **E** bewerken · **T** kerst-tekeningen toevoegen · **D** donker/licht · **F** volledig scherm · **Esc** klaar

**Opslag:** standaard in de browser van het apparaat. Vul `FIREBASE_CONFIG` in `index.html` in om te delen tussen telefoon en digibord.

**Raadsels:** `raadsels/` bevat de breinbrekers en droedels uit *raadsel-in-de-linde-stijl* (webp + kleine voorbeeldjes) met antwoorden in `raadsels/raadsels.json`. Kies op woensdag in de bewerkmodus via 📚 Raadsel kiezen.

**Tekeningen (kerstslinger/sneeuw):** worden opgeslagen in `tekeningen/` met `tekeningen/tekeningen.json` als lijst. Om vanuit de app te uploaden: maak een fine-grained token (alleen deze repo, *Contents: Read and write*) en koppel het via 🎄 Tekeningen → 🔑 Koppelen. Het token blijft alleen in die browser.
