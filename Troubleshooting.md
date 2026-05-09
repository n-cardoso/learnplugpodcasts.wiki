No translation appears:

- Confirm the filter is enabled in `Manage filters`.
- Confirm `Enable AI translation` is enabled in the plugin settings.
- Confirm the OpenAI API key is configured.
- Confirm the current Moodle language is different from the source language.
- Confirm the current Moodle language is installed as a Moodle language pack.
- Confirm the target language is allowed globally and in the course.
- Confirm the content field is passed through Moodle filters.
- Confirm the text is not inside a skipped HTML element such as `code`, `pre`, `script`, `style`, `iframe` or `math`.
- Confirm the text is not too short and does not exceed `Maximum characters per request`.

Topic names are not translated:

- Topic and section names are often rendered outside Moodle's formatted text filter pipeline.
- If the course format does not apply filters to those names, this filter will not translate them.

Learners appear to trigger API calls:

- The first learner who requests a missing translation can trigger an API call.
- Later learners reuse the cached or reviewed translation.
- If cache lifetime expires, provider/model changes, target language changes, or source text changes, a new API call may
  be required.

Corrections to a translation are lost:

- Corrections should be saved through the reviewed translations page.
- Editing only the automatic cache row is not the intended workflow.
- Reviewed translations are checked before the automatic cache and are stable until edited or disabled.
