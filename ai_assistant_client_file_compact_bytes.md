
Filters the target preview size for compacted browser-side text
attachments.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_client_file_compact_bytes',
    function( int $bytes ) {
        // Your code here.
        return $bytes;
    }
);
```

## Parameters

- *`int`* `$bytes` Compact preview target size in bytes. Default 32768.

## Files

- [includes/class-chat-ui.php:334](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L334)
```php
apply_filters('ai_assistant_client_file_compact_bytes', 32 * 1024)
```



[← All Hooks](Hooks)
