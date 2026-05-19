## Auto-generated Example

```php
add_filter(
   'ai_assistant_welcome_tip_limit',
    function(
        int $int,
        $context
    ) {
        // Your code here.
        return $int;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$int`
- `$context`

## Files

- [includes/class-chat-ui.php:298](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L298)
```php
apply_filters('ai_assistant_welcome_tip_limit', 2, $context)
```



[← All Hooks](Hooks)
