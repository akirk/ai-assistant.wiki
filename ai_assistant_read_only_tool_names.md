
Filters tool names that are permitted for read-only users.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_read_only_tool_names',
    function(
        array<int,string> $read_only_tools,
        string $tool_name,
        array $arguments
    ) {
        // Your code here.
        return $read_only_tools;
    },
    10,
    3
);
```

## Parameters

- *`array<int,string>`* `$read_only_tools` Read-only tool names.
- *`string`* `$tool_name` Requested tool name.
- *`array`* `$arguments` Requested tool arguments.

## Files

- [includes/class-executor.php:50](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L50)
```php
apply_filters('ai_assistant_read_only_tool_names', $read_only_tools, $tool_name, $arguments)
```



[← All Hooks](Hooks)
