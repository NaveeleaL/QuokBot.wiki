# Translating QuokBot

QuokBot is available in English and German. New languages are very welcome!

## How translations work

- The texts in the code are English. Every language file in the `languages` folder maps **English text → translation**.
- Anything missing in a language file is shown in English, so a partial translation already works.
- QuokBot reloads the language file when it changes. Switch the language under **Settings → Language** and reload the window to see your changes.

## Create a new language

1. Copy `languages/en.json` and rename the copy to the language code, e.g. `fr.json` (French), `es.json` (Spanish) or `pt-br.json` (Brazilian Portuguese).
2. At the top, set `"@sprache"` to the name of the language in that language, e.g. `"Français"`.
3. Translate the **values on the right**. Keep the **keys on the left** exactly as they are.

```json
"Saved": "Enregistré",
"{n} channels": "{n} chaînes",
```

## Rules

- **Keep placeholders** like `{name}`, `{n}` or `{channel}`. You may move them inside the sentence. Placeholders that users type into their own messages (like `{channel}` or `{months}`) may also use names in your language if QuokBot knows them; when in doubt, keep the English ones.
- Keep symbols like `·`, `…`, `“ ”` and line breaks where they make sense in your language.
- Keep it short. Buttons and tabs don't have much space.
- Don't translate names: QuokBot, Twitch, 7TV, Auto-Mod.

## Check your file

From the repository folder, run:

```text
python .github/scripts/check.py
```

It checks that the file is valid JSON and that the placeholders match. The same check runs automatically on every pull request.

## Send it in

Open a pull request with your file, see the [contributing guide](https://github.com/NaveeleaL/QuokBot/blob/main/CONTRIBUTING.md). Don't forget to add yourself to `CREDITS` at the top of `quokbot.py`!

New languages also need a button under **Settings → Language**. That part can be done by the maintainer.
