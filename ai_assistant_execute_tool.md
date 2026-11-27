## Auto-generated Example

```php
add_filter(
   'ai_assistant_execute_tool',
    function(
        $ret,
        $tool_name,
        $arguments,
        $permission,
        $conversation_id,
        $this
    ) {
        // Your code here.
        return $ret;
    },
    10,
    6
);
```

## Parameters

- `$ret`
- `$tool_name`
- `$arguments`
- `$permission`
- `$conversation_id`
- `$this`

## Files

- [includes/class-executor.php:54](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L54)
```php
apply_filters(
            'ai_assistant_execute_tool',
            null,
            $tool_name,
            $arguments,
            $permission,
            $conversation_id,
            $this
        )
```



[← All Hooks](Hooks)
