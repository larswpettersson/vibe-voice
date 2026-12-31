# Vibe Voice

Ett arbetssätt för att diktera och lyssna i Vibe Work på iOS och sedan
utveckla i Vibe Code. Detta är inte en app eller ett plugin.

**Diktera → lyssna och justera → spara specifikationen i Git → bygg i Vibe Code**

## Inställningar i Vibe för iOS

| Inställning | Värde | Effekt |
| --- | --- | --- |
| Voice | `Hugo (en_GB)` eller `Default` | Hugo läser svenska med lätt engelsk brytning |
| Read new replies aloud automatically | På | Nya svar läses upp |
| Autosend (i röstpanelen) | Off | Granska texten innan den skickas |

## Arbetssätt

1. Tryck på mikrofonen i Work och beskriv på svenska vad du vill bygga.
2. Lyssna på svaret och justera tills specifikationen är klar.
3. Spara den i repot, t.ex. som `prompts/funktion.md`.
4. Be Vibe Code läsa filen och bygga utifrån den.

Repofilen är originalet. Vibe Code ska inte förutsättas se chattar eller filer i Work.

## Bra att veta

- Svenska saknas i Mistrals lista över röstspråk men fungerade i vårt test (december 2026).
- Röstmeddelanden kan användas för modellträning på Free, Pro, Max och Team.
  Du kan välja bort det under Settings → Data & Account Controls.

## Referenser

- [Use Voice mode](https://docs.mistral.ai/vibe/work/web/voice-mode)
- [Choose Work or Code](https://docs.mistral.ai/vibe/choose-chat-work-code)
