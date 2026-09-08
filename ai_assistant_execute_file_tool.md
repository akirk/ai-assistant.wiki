## Auto-generated Example

```php
add_filter(
   'ai_assistant_execute_file_tool',
    function(
        $ret,
        $tool_name,
        $arguments,
        $conversation_id,
        $this
    ) {
        // Your code here.
        return $ret;
    },
    10,
    5
);
```

## Parameters

- `$ret`
- `$tool_name`
- `$arguments`
- `$conversation_id`
- `$this`

## Files

- [includes/class-executor.php:26](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L26)
```php
apply_filters('ai_assistant_execute_file_tool', null, $tool_name, $arguments, $conversation_id, $this)
```



[← All Hooks](Hooks)
