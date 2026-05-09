The plugin stores API usage metadata for automatic translations when the provider returns token usage.

Stored fields include:

- API calls.
- Input tokens.
- Output tokens.
- Cached input tokens.
- Total tokens.
- Input price.
- Cached input price.
- Output price.
- Estimated cost in USD.

Usage and estimated cost are shown on the reviewed translations page for administrators and course reviewers.

Costs are estimates. They are calculated from the token counts returned by the provider and the prices configured in the
plugin settings at the time the cache entry is saved. If provider pricing changes, update the price settings.

Cached and reviewed translations do not create new API calls.