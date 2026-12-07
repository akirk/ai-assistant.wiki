
Filters the display order for tools within permission tabs.

Lower numbers appear first within a group. Unknown tools keep their
relative registration order after known tools in that group.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_order',
    function( array<string,int> $tool_order ) {
        // Your code here.
        return $tool_order;
    }
);
```

## Parameters

- *`array<string,int>`* `$tool_order` Tool name => priority.

## Files

- [includes/class-settings.php:469](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L469)
```php
apply_filters('ai_assistant_tool_order', $tool_order)
```



[← All Hooks](Hooks)
