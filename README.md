# Vibe Voice
# 
# Ett arbetss**ätt för rö**ststyrd utveckling med Vibe – inte en egen app eller ett plugin.

Vibe Voice beskriver hur du använder Vibe-ap**pen (Work) för di**ktering och automatisk
uppläsning, och hur det stöttar utvecklingsarbetet i Vibe Co**de. Kärnf**lödet:

Svenska **in (diktering) → svar på svenska → automatisk uppläsning → utveckling i Vibe Code.**

## **1. Vi**be-appen (Work) – grundinställningar
## 
## Inställningarna nedan är verifierade i Vibe-appen för iOS (Settings → App):

| Inställning | Värde | Effekt |
| — | — | — |
| Language | Au**tomatic** eller valfritt | Styr gränssnittet, inte dikteringsspråket |
| Voice | `Hugo **(en_**GB)` eller `Default` | Hugo läser svenska med lätt engelsk brytning – testat och fullt tillräckligt. `Default` detekterar språket i texten automatiskt |
| Read new repl**ies aloud automatically | På | Nya s**var läses upp automatiskt – eyes-free, utan Siri eller Back Tap |
| Autosend (i r**östpanel**en) | On/Off | On: dikterat skickas direkt (bäst ute). Off: du granskar transkriberingen först |

Diktering: tr**yck på mik**rofonikonen nere till höger i chatten. Svenska fungerar att
diktera även om svenska inte finns i röstlägets språklista. iOS egen diktering
(mikrofonen på tangentbordet) fungerar också i alla textfält.

Språk: ingen **särski**ld språkinstruktion behövs – Vibe svarar på svenska när du
dikterar på svenska. Custom instructions (i webbappen chat.mistral.[ai,
under Conte](https://chat.mistral.ai)xt → Ins**tructions) kan använda**s för andra återkommande preferenser.
De gäller nya uppgifter från och med nu, och en skill som aktiveras med `@` har företräde.

2. Arbetssätt vid utveckling

Diktera på sv**enska i Work – beskriv va**d du vill bygga eller ändra.
Låt Work form**ulera längre specifikationer i ett Projek**t när uppgiften är omfattande.
1. Spara långa i**nstruktioner som filer i Git (t.ex. `prom**pts/…` i ett repo). Samma fil
1.    kan bifogas i Work-projektet och läsas av Vibe Code – en källa, två ytor.
Bygg i Vibe C**ode med specifik**ationen som underlag.

3. Vibe Code – egen yta, egna instruktioner

- Work och Code är separata ytor**. Vibe Code k**an inte läsa Work-projektens chattar,
-   filer eller instruktioner direkt. Dela därför instruktioner via repofiler (se avsnitt 2).
- Code har egna instruktionsmekanismer: `AGENTS.md`, `.vibe/skills/` och plugins
-   (`plugin.json` med skills, MCP-servrar och hooks).
Plugins körs i CLI, VS Code-**tillägget och Vibe Desktop – inte i mobilappen.
Code Web kö**r **fjärrses**sioner direkt mot GitHub-repon och kan startas från flera ytor.

4. Kända begränsningar (december 2026)

- Konversations**läge: Mistral doku**menterar rubriken ”Talk with Wo*rk in conversation mode”
- men avsnitte*t är tomt, och läget hittades varken i iOS-appen eller webbappen.
  Automatisk uppläsning av nya svar fungerar däremot (se avsnitt 1).
- Svenska sakna**s i röstlägets** språklista, men både diktering och uppläsning fungerar –
-   Hugo läser svenska med lätt engelsk brytning.
Shortcuts-akt**ionen ”Speak Text” kan inte välja Personlig röst.
- Personlig rö**s**t fungerar med** iOS funktioner Live Speech och Läs upp markering/skärm,
-   men inte inuti Vibe-appen.
- Röstmeddelanden kan på Free/Pro/Max/Team användas för modellträning om du inte väljer
-   bort det (Settings → Data & Account Control).

5. Referenser

Use Voice mod[e
Set custom i](https://docs.mistral.ai/vibe/work/voice-mode)n[structions
Choose Work](https://docs.mistral.ai/vibe/work/web/custom-instructions) o[r Code
- Vibe Code Pl](https://docs.mistral.ai/vibe/choose-chat-work-code)u[gins
- Create a Per](https://docs.mistral.ai/vibe/code/cli/plugins)s[onal Voice (Apple)
