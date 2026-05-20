
Filters conversation export formats.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_conversation_export_formats',
    function(
        array $formats,
        array $conversation = null
    ) {
        // Your code here.
        return $formats;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$formats` Export format definitions keyed by format slug.
- *`array|null`* `$conversation` Conversation export data during download, null while building UI config.

## Files

- [includes/class-conversations.php:145](https://github.com/akirk/ai-assistant/blob/main/includes/class-conversations.php#L145)
```php
apply_filters('ai_assistant_conversation_export_formats', $formats, $conversation)
```



[← All Hooks](Hooks)
