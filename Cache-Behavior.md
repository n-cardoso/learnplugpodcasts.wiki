Automatic translations are stored in:

```text
filter_ai_translate_cache
```

The cache key is based on:

- Original source text.
- Source language.
- Target language.
- Provider.
- Model.

This means one OpenAI request can serve many learners when the source text, target language, provider and model are the
same.

The plugin checks the cache before calling OpenAI. If a matching cache entry exists and has not expired, no API request
is sent.