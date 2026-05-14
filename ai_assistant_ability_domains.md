
Filter the ability domains injected into the AI system prompt.

Returns an associative array mapping a plugin slug to a comma-separated list
of topic keywords. The AI is instructed to always use the `ability` tool for
these topics instead of generic tools like `run_php`, `find`, or `db_query`.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_ability_domains',
    function( array<string,string> $domains ) {
        // Your code here.
        return $domains;
    }
);
```

## Parameters

- *`array<string,string>`* `$domains` Map of plugin slug => comma-separated topic keywords.

## Files

- [includes/class-chat-ui.php:149](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L149)
```php
apply_filters('ai_assistant_ability_domains', [])
```

- [includes/class-settings.php:2295](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L2295)
```php
apply_filters('ai_assistant_ability_domains', [])
```



[← All Hooks](Hooks)
