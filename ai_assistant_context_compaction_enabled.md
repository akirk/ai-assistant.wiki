
Filters the maximum number of consecutive failed tool rounds before
the assistant stops retrying.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_context_compaction_enabled',
    function( int $rounds ) {
        // Your code here.
        return $rounds;
    }
);
```

## Parameters

- *`int`* `$rounds` Maximum consecutive failed tool rounds. Default 3.

## Files

- [includes/class-chat-ui.php:426](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L426)
```php
apply_filters('ai_assistant_context_compaction_enabled', true)
```



[← All Hooks](Hooks)
