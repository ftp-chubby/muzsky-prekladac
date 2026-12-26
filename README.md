# Mužský překladač

Satirický překlad mužských jednoslovných odpovědí do lidštiny. Trochu ho omluví a poradí, co odepsat.

„Hm.“ Překlad: „Slyšel jsem zvuk.“ Na jeho obranu: zareagoval hned a bez přípravy.

**Bez instalace:** https://ftp-chubby.github.io/muzsky-prekladac/

## Instalace v Claude

1. Na počítači otevři [claude.ai/plugins](https://claude.ai/plugins) a zvol Add, pak Add marketplace.
2. Vlož `https://github.com/ftp-chubby/muzsky-prekladac`.
3. Nainstaluj plugin muzsky-prekladac.
4. Zapni u marketplace Sync automatically, ať ti chodí aktualizace.
5. V novém chatu napiš třeba „odepsal mi hm, co to znamená“.

## Instalace přes terminál (Claude Code, Codex, Cursor)

```
npx skills add ftp-chubby/muzsky-prekladac -g
```

Aktualizace:

```
npx skills update muzsky-prekladac -g
```

## ChatGPT

1. Vytvoř si v ChatGPT nový projekt.
2. Do jeho instrukcí vlož obsah souboru [instrukce-pro-chatgpt.md](chatgpt/instrukce-pro-chatgpt.md).
3. Piš do chatů v tomto projektu. Novou verzi je potřeba vložit ručně.

## Vydání nové verze (pro autora)

1. Uprav `plugins/muzsky-prekladac/skills/muzsky-prekladac/SKILL.md`.
2. Zvyš `version` v `plugins/muzsky-prekladac/.claude-plugin/plugin.json`.
3. Nahraj změny na GitHub.
4. Stejnou úpravu přenes i do `chatgpt/instrukce-pro-chatgpt.md`.

## Změny

- **1.3.0:** Soud zrušen. Zpátky k překladateli z mužštiny, který muže kryje jako kámoš.
- **1.2.0:** Muž dostal obhájce. Víc satiry, u vážných věcí obhájce skládá mandát.
- **1.1.0:** Lidštější odpovědi. Pravidla pro češtinu jsou inspirovaná skillem [humanizer](https://github.com/blader/humanizer) (Siqi Chen, licence MIT).
- **1.0.0:** První verze.
