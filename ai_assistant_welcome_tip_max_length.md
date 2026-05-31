## Auto-generated Example

```php
add_filter(
   'ai_assistant_welcome_tip_max_length',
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

- [includes/class-chat-ui.php:544](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L544)
```php
apply_filters('ai_assistant_welcome_tip_max_length', 280, $context)
```



[← All Hooks](Hooks)
