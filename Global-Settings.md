Global settings are configured by a Moodle administrator.

Main settings:

- `Enable AI translation`: Turns translation on or off.
- `Translation provider`: Currently OpenAI.
- `OpenAI API key`: Stored securely and never rendered back into the form.
- `OpenAI model`: Model ID used with the OpenAI Responses API.
- `OpenAI input price`: USD per 1 million non-cached input tokens.
- `OpenAI cached input price`: USD per 1 million cached input tokens.
- `OpenAI output price`: USD per 1 million output tokens.
- `Source language`: Moodle language code of the original course content.
- `Allowed target languages`: Site-level list of target languages selected from installed language packs.
- `Maximum characters per request`: Maximum text-node size sent to the provider.
- `Cache lifetime`: Seconds to keep automatic cached translations. Use `0` to keep them until manually removed.
- `Show translation notice`: Adds a visible "Translated by AI" notice.
- `Debug mode`: Sends diagnostics to Moodle `debugging()` only. API keys are never logged.

If `Allowed target languages` is empty, all installed Moodle language packs are allowed at site level.