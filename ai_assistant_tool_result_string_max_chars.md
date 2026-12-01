
Filters the maximum string field size kept inside compacted tool
results.

Longer string values are truncated with context metadata before the
result is sent to the provider.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_result_string_max_chars',
    function( int $chars ) {
        // Your code here.
        return $chars;
    }
);
```

## Parameters

- *`int`* `$chars` Maximum string field size in characters. Default 8192.

## Files

- [includes/class-chat-ui.php:373](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L373)
```php
apply_filters('ai_assistant_tool_result_string_max_chars', 8 * 1024)
```



[← All Hooks](Hooks)
