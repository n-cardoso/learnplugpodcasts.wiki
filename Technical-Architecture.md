Main files:

```text
filter.php
classes/text_filter.php
classes/manager.php
classes/html_processor.php
classes/cache_manager.php
classes/review_manager.php
classes/course_settings_manager.php
classes/language_options.php
classes/provider/provider_interface.php
classes/provider/openai_provider.php
classes/task/cleanup_cache.php
manage.php
review.php
languages.php
settings.php
db/install.xml
db/upgrade.php
db/access.php
lang/en/filter_ai_translate.php
```

Provider contract:

```php
public function translate(
    string $text,
    string $sourcelang,
    string $targetlang,
    array $options = []
): string;
```

The OpenAI provider uses Moodle's `curl` class and calls:

```text
https://api.openai.com/v1/responses
```

Provider failures are handled gracefully. If the provider fails, the original text is returned.
