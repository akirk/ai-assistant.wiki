
Filters the maximum text attachment size that may be inserted into
the conversation as direct private context.

Larger browser-side text attachments are offered as compact previews
instead of being inserted in full.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_client_file_context_bytes',
    function( int $bytes ) {
        // Your code here.
        return $bytes;
    }
);
```

## Parameters

- *`int`* `$bytes` Maximum direct-insert size in bytes. Default 131072.

## Files

- [includes/class-chat-ui.php:339](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L339)
```php
apply_filters('ai_assistant_client_file_context_bytes', 128 * 1024)
```



[← All Hooks](Hooks)
