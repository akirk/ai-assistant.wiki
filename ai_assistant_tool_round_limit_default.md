
Filters the default maximum number of consecutive tool-call rounds
before the assistant stops the loop.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_round_limit_default',
    function( int $rounds ) {
        // Your code here.
        return $rounds;
    }
);
```

## Parameters

- *`int`* `$rounds` Maximum default tool-call rounds. Default 25.

## Files

- [includes/class-chat-ui.php:401](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L401)
```php
apply_filters('ai_assistant_tool_round_limit_default', 25)
```



[← All Hooks](Hooks)
