# KryptonSpellChecker

`KryptonSpellChecker` is an opt-in component in `Krypton.Toolkit.Utilities`. It checks spelling with the Windows spell checker and can check grammar against an endpoint the application configures. The core `Krypton.Toolkit` assembly does not reference either engine. The component is packed only through `Krypton.Standard.Toolkit`.

## Architecture

One pipeline serves continuous, on-demand, and validation checks. A mode decides when a check runs. A provider decides what runs. The language decides which Windows checker is created.

```
KryptonSpellChecker
  -> SpellCheckPipeline
       -> ISpellCheckProvider     (Windows ISpellChecker, or a registered provider)
       -> IGrammarCheckProvider   (optional; LanguageTool HTTP client when an endpoint is set)
       -> word lists              (personal, custom, session, per control)
  -> ISpellCheckerControlAdapter  (text box, rich text, editable combo, live grid editor, or a custom adapter)
```

Precedence, in order:

1. The request: language, spelling and/or grammar, range, suggestion limit, and optional language spans. A request does not turn a disabled mode back on.
2. Per-control `Inherit` / `Enabled` / `Disabled`.
3. The component defaults.
4. The provider. A missing proofing language is unavailable. `en-GB` is not replaced with `en-US`.

A control is checked only after the extender enables it. The constructor does not call COM, start a timer, or open a file.

## Public API

Namespace `Krypton.Toolkit.Utilities`.

| Member | Role |
| --- | --- |
| `ContinuousChecking`, `OnDemandChecking`, `ValidationChecking` | Independent modes. All default to on. |
| `SpellingEnabled`, `GrammarEnabled` | Spelling defaults to on. Grammar defaults to off. |
| `Language` | Culture name. Empty means unset. |
| `DebounceInterval` | Idle time before a continuous check. Default 400 ms. |
| `SuggestionLimit` | Suggestions stored on each issue. Default 8. |
| `GrammarEndpoint` | LanguageTool-compatible URL. Empty sends nothing. |
| `UseWindowsSpellChecker` | Use Windows when no registered provider supports the language. Default on. |
| `AutomaticLanguageDetection` | Reserved. Version 120 does not detect a language. |
| `CheckAsync`, `CheckTextAsync`, `ValidateAsync` | Async checks. Each accepts `CancellationToken`. |
| `RegisterSpellingProvider`, `RegisterGrammarProvider`, `RegisterAdapter` | Replace or extend the engines and the controls. |
| `AvailableLanguages` | Languages the providers can actually check. |
| `IgnoreWord`, `AddToPersonalDictionary`, `AddToCustomDictionary` | Filter spelling hits. Files are UTF-8, one word per line, for one culture. |

`ValidateAsync` returns a result and does not change text, adornments, or form submission. `ApplySuggestion` is the only path that replaces text. The caret is restored when it was outside the replaced span.

Events: `CheckCompleted` (one per pass), `DiagnosticsChanged` (adornments changed; validation does not raise this), `ProviderError` (no document text).

Offsets are UTF-16 code units. An issue that would split a surrogate pair or a combining mark is widened to the whole character.

## Controls

Built-in adapters:

- `KryptonTextBox`, including a ribbon or tool-strip host when that inner box is enabled. Password, read-only, disabled, and design mode are skipped.
- `KryptonRichTextBox`. Replacement uses `Select` and `SelectedText`, so surrounding RTF and undo survive. Underlines are painted; they are not written into the RTF.
- Editable `KryptonComboBox` (`DropDown` and `Simple`). `DropDownList` is refused. The wave is drawn on the closed text and on the focused edit.
- `DataGridView` and `KryptonDataGridView` text cells. The live editor and the idle cells that are on screen both show the wave. The cell being edited is left to the editor.

A third party implements `ISpellCheckerControlAdapter` and passes a factory to `RegisterAdapter`. The factory is not a subclass of a Krypton control. The TestForm demo registers one for a plain `TextBox`.

Toolkit raises internal paint and context-menu events. With no subscriber, painting and the existing menu are unchanged. When the pointer is on an issue, the suggestion menu offers replacements, ignore, add to the personal or custom dictionary, and recheck. An assigned `KryptonContextMenu` gets that group prepended. Otherwise the component shows its own menu and marks the message handled.

## Windows spelling

COM types stay inside the spell-checker folder. The provider calls `Check` and `Suggest`. It does not call `Add`, `Ignore`, or `ComprehensiveCheck`, so it does not write the Windows user dictionary and it does not label Windows contextual hits as grammar.

One `ISpellChecker` is cached per language tag. COM calls are serialized. Text is read on the UI thread and checked off the UI thread. Cancellation happens between pieces of a long string; a single COM call is not aborted. A newer edit drops the in-flight result.

Windows 7, or a machine with no proofing language, still loads the component. That check returns `Unavailable`.

## Grammar

`IGrammarCheckProvider` is optional. The built-in client posts to `{endpoint}/v2/check` and reads `{endpoint}/v2/languages`. There is no default URL. Spelling still runs when grammar is unavailable. Misspellings from the grammar service are ignored so they are not reported twice.

## Word lists

Personal, custom, session, and per-control lists are separate. A word stored for `en-GB` is not accepted for `en-US`. `Ignore` hides one occurrence until the text changes. `Ignore all` hides the word on that control. These lists filter Windows results. They are not written to the Windows user dictionary.

`.kdic` is the Krypton word list: UTF-8, a `# culture:` header, then one word per line. `LoadCustomDictionary(path)` reads that culture from the header. The `(path, culture)` overload uses the header when it is present. `SaveCustomDictionary` writes this format and does not rewrite a Hunspell file.

`.dic` is a Hunspell dictionary. The matching `.aff` is the sibling with the same base name. A missing `.aff` fails the load. The culture is the argument, or `en_GB` / `en-GB` taken from the file name when that name is a known culture. Acceptance covers stems and inflected forms: prefix and suffix rules, cross product, continuation flags to a depth of three, `NEEDAFFIX`, `FORBIDDENWORD`, `KEEPCASE`, and `FULLSTRIP`. Compounding, suggestion tables, and character maps are ignored. Windows still supplies suggestions.

`UnloadCustomDictionary` drops a file loaded earlier. Words added with `AddToCustomDictionary` stay.

## Squiggles

Spelling issues are a wave. Other kinds are a dotted line. The colours come from the palette: `GetSpellCheckSpellingColor` and `GetSpellCheckGrammarColor`. A builtin theme supplies red `196, 32, 32` and blue `30, 90, 180`. A custom palette exposes `SpellCheck.Spelling` and `SpellCheck.Grammar`; `Color.Empty` inherits the base palette. High contrast still uses the window frame colour, and the menu text does not rely on colour.

The wave is drawn on `KryptonTextBox`, `KryptonRichTextBox`, a plain `TextBox` that has an adapter, the closed `KryptonComboBox` text, the focused combo edit, the live grid editor, and idle text cells in `DataGridView` and `KryptonDataGridView`. Idle cells are checked when they are visible. The cell being edited is left to the editor.

## Version 120 limits

- Hunspell loading accepts inflected forms. It does not apply compounding, `REP` / `MAP` / `ICONV` / `BREAK`, or Hunspell suggestions.
- No automatic language detection. `CheckTextAsync` can already take language spans. Controls do not infer spans.
- Grammar works only against an endpoint the application sets.
- Language coverage for the Windows checker equals the installed proofing packs. On a development machine used for this work, an installed pack was checked and `en-US` / `en-GB` were not both present, so those two names are not claimed as installed here.
- Personal dictionaries are application files, not the Windows user dictionary.

## Validation

TestForm: `KryptonSpellCheckerDemo`, registered on the start screen as "Spell checker (#4750)".

NUnit: `SpellCheckerTests` in `Krypton.Toolkit.Utilities.Tests`. Windows tests call `Assert.Ignore` when the proofing language is not installed.
