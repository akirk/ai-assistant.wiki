## Auto-generated Example

```php
add_filter(
   'ai_assistant_chat_system_prompt',
    function(
        $get_system_prompt,
        $current_ai_changes
    ) {
        // Your code here.
        return $get_system_prompt;
    },
    10,
    2
);
```

## Parameters

- `$get_system_prompt`
- `$current_ai_changes`

## Files

- [includes/class-chat-ui.php:283](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L283)
```php
apply_filters(
            'ai_assistant_chat_system_prompt',
            $settings->get_system_prompt(),
            $current_ai_changes
        )
```



[← All Hooks](Hooks)
