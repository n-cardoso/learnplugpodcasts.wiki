The plugin does not intentionally store user-specific translation preferences.

It stores content translation data for performance and review:

- Original rendered text fragments.
- Translated rendered text fragments.
- Language codes.
- Provider and model metadata.
- API usage and estimated cost metadata.
- Course-level language configuration.

When OpenAI is selected and configured, eligible text fragments may be sent to OpenAI for translation. Avoid placing
personal, confidential or regulated data in course content that should not be sent to an external provider.

The OpenAI API key is stored in Moodle configuration and is not shown back in the settings form. Debug mode uses Moodle
`debugging()` and does not log API keys.