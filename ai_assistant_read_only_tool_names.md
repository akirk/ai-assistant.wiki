## Auto-generated Example

```php
add_filter(
   'ai_assistant_read_only_tool_names',
    function(
        $read_only,
        $tool_name,
        $arguments
    ) {
        // Your code here.
        return $read_only;
    },
    10,
    3
);
```

## Parameters

- `$read_only`
- `$tool_name`
- `$arguments`

## Files

- [includes/class-executor.php:39](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L39)
```php
apply_filters('ai_assistant_read_only_tool_names', $read_only, $tool_name, $arguments)
```



[← All Hooks](Hooks)
