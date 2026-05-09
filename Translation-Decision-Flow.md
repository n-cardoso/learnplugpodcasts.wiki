For each rendered content fragment, the plugin checks:

1. The plugin is enabled.
2. The text is not empty and is long enough to translate.
3. The current Moodle language from `current_language()` is different from the configured source language.
4. The current Moodle language is an installed language pack.
5. The current Moodle language is allowed by site-level and course-level language settings.
6. The text node is safe to translate.
7. A reviewed translation exists.
8. A cached automatic translation exists.
9. The provider is configured and available.

Only if no reviewed or cached translation exists will the plugin call the provider API.