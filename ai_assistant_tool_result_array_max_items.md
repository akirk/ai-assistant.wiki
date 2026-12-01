
Filters the maximum number of array items retained when compacting
tool results.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_result_array_max_items',
    function( int $items ) {
        // Your code here.
        return $items;
    }
);
```

## Parameters

- *`int`* `$items` Maximum retained array items. Default 40.

## Files

- [includes/class-chat-ui.php:380](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L380)
```php
apply_filters('ai_assistant_tool_result_array_max_items', 40)
```



[← All Hooks](Hooks)
