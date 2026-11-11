
Filters the complete system prompt before the skills summary is appended.

Tool extensions can append instructions for their own tools without
coupling those instructions to AI Assistant core.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_system_prompt',
    function(
        string $prompt,
        string[] $enabled_tools,
        array $wp_info,
        Settings $settings
    ) {
        // Your code here.
        return $prompt;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$prompt` System prompt text.
- *`string[]`* `$enabled_tools` Tool names enabled for the current user.
- *`array`* `$wp_info` Current WordPress/site context.
- *`Settings`* `$settings` Settings instance.

## Files

- [includes/class-settings.php:3932](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L3932)
```php
apply_filters('ai_assistant_system_prompt', $prompt, $enabled_tools, $wp_info, $this)
```



[← All Hooks](Hooks)
