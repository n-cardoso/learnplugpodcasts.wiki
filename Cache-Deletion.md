Expired automatic cache entries are cleaned by the scheduled task:

```text
Clean up AI translation cache
```

The task uses the `Cache lifetime` setting.

Important behavior:

- If `Cache lifetime` is greater than `0`, entries older than that value can be removed by the scheduled task.
- If `Cache lifetime` is `0`, the scheduled task does not delete automatic cache entries.
- Moodle's normal cache purge does not remove these database cache rows.
- Immediate full deletion currently requires manual database deletion by an administrator.

Reviewed translations are stored separately and are not deleted by the cache cleanup task.