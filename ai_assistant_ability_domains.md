
Filter the ability domains passed to the JavaScript chat config.

Returns an associative array mapping a plugin slug to a comma-separated list
of topic keywords. The AI uses these keywords to decide when to reach for your
plugin's abilities instead of generic tools like `run_php` or `db_query`.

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

- [includes/class-settings.php:1573](https://github.com/akirk/ai-assistant/blob/fix-extract-hooks-workflow/includes/class-settings.php#L1573)
```php
apply_filters('ai_assistant_ability_domains', [])
```

- [includes/class-chat-ui.php:140](https://github.com/akirk/ai-assistant/blob/fix-extract-hooks-workflow/includes/class-chat-ui.php#L140)
```php
apply_filters('ai_assistant_ability_domains', [])
```



[← All Hooks](Hooks)
