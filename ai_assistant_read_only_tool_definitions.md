
Filters read-only tool definitions.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_read_only_tool_definitions',
    function(
        array<int,array<string,mixed>> $tools,
        Tools $this
    ) {
        // Your code here.
        return $tools;
    },
    10,
    2
);
```

## Parameters

- *`array<int,array<string,mixed>>`* `$tools` Read-only tool definitions.
- *`Tools`* `$this` Tool registry instance.

## Files

- [includes/class-tools.php:58](https://github.com/akirk/ai-assistant/blob/main/includes/class-tools.php#L58)
```php
apply_filters('ai_assistant_read_only_tool_definitions', $tools, $this)
```



[← All Hooks](Hooks)
