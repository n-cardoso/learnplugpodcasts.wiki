AI Translate is a Moodle text filter that translates rendered Moodle course content into the learner's current Moodle
language. It uses configurable LLM providers, currently OpenAI, and stores translations in Moodle database tables so
the same content does not call the API repeatedly.

This is a Moodle text filter, not a full site translator. It translates content only when Moodle sends that content
through the text filter pipeline.
