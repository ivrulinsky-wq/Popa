RP Phone for SillyTavern
Version 1.1.0

Install by copying RPPhone into SillyTavern/public/scripts/extensions/third-party/
Reload ST, open Extensions and use the RP Phone launcher.

Features: compact draggable overlay; independent local messenger and call transcripts; character discovery/custom contacts; manual game clock and basic RU/EN time parser; notes and wallpaper themes.

Private replies use documented generateQuietPrompt({ quietPrompt }) and are stored only in localStorage. The extension does not append phone messages to the main chat array.

Call microphone/speaker toggles are UI-only; calls are text RP. No runtime test against your specific ST build was possible. If context/event APIs differ, generation reports an error without adding messages to the main chat.
