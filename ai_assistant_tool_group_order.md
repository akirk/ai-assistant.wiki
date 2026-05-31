
Filters the display order for tool permission tabs.

Lower numbers appear first. Unknown groups keep their relative
registration order after known groups.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_group_order',
    function( array<string,int> $group_order ) {
        // Your code here.
        return $group_order;
    }
);
```

## Parameters

- *`array<string,int>`* `$group_order` Group label => priority.

## Files

- [includes/class-settings.php:377](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L377)
```php
apply_filters('ai_assistant_tool_group_order', $group_order)
```



[← All Hooks](Hooks)
