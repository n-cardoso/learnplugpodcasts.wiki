Teachers and administrators can review automatic translations and save edited versions.

Course page:

```text
Course > AI reviewed translations
```

Admin page:

```text
Site administration > Plugins > Filters > AI Translate > Reviewed translations
```

Reviewed translations are used before automatic cache entries. They do not expire with the automatic cache lifetime.

Typical workflow:

1. A learner opens content in a target language.
2. The plugin creates an automatic translation and stores it in the cache.
3. A teacher opens the reviewed translations page.
4. The teacher edits the cached translation and saves it as reviewed.
5. Future learners see the reviewed version instead of the automatic cached version.

If the original source text changes, the source hash changes. The old reviewed translation no longer matches the new
source text, so the plugin may create a new automatic translation for the changed content.