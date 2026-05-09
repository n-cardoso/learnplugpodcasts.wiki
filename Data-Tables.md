The plugin uses three database tables:

```text
filter_ai_translate_cache
filter_ai_translate_review
filter_ai_translate_course
```

Table purposes:

- `filter_ai_translate_cache`: Automatic translations returned by the provider.
- `filter_ai_translate_review`: Human-reviewed translation overrides.
- `filter_ai_translate_course`: Course-level allowed target-language settings.