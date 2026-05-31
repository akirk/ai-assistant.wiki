
Filters the maximum number of consecutive failed tool rounds before
the assistant stops retrying.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_round_limit_consecutive_failures',
    function( int $rounds ) {
        // Your code here.
        return $rounds;
    }
);
```

## Parameters

- *`int`* `$rounds` Maximum consecutive failed tool rounds. Default 3.

## Files

- [includes/class-chat-ui.php:387](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L387)
```php
apply_filters('ai_assistant_tool_round_limit_consecutive_failures', 3)
```



[← All Hooks](Hooks)
