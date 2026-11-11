
Filters the default enabled tools for new installations.

High-risk extension tools should usually register metadata without
enabling themselves by default.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_default_enabled_tools',
    function( array<int,string> $tools ) {
        // Your code here.
        return $tools;
    }
);
```

## Parameters

- *`array<int,string>`* `$tools` Default enabled tool names.

## Files

- [includes/class-settings.php:281](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L281)
```php
apply_filters('ai_assistant_default_enabled_tools', $tools)
```



[← All Hooks](Hooks)
