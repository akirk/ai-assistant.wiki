
Filters tool metadata used by permissions UI and capability mapping.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_meta',
    function( array<string,array{label:string,group:string,dangerous:bool}> $tools ) {
        // Your code here.
        return $tools;
    }
);
```

## Parameters

- *`array<string,array{label:string,group:string,dangerous:bool}>`* `$tools` Tool metadata keyed by tool name.

## Files

- [includes/class-settings.php:340](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L340)
```php
apply_filters('ai_assistant_tool_meta', $tools)
```



[← All Hooks](Hooks)
