
Filters how many distinct recent read_file result windows are kept
in provider requests even after a later assistant message consumes
them. Keeping a small working set prevents chunked file reads from
alternating between already-read offsets. Same-path file mutations
still invalidate old read windows.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_stale_read_file_result_keep_limit',
    function( int $count ) {
        // Your code here.
        return $count;
    }
);
```

## Parameters

- *`int`* `$count` Distinct read_file windows to keep. Default 8.

## Files

- [includes/class-chat-ui.php:386](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L386)
```php
apply_filters('ai_assistant_stale_read_file_result_keep_limit', 8)
```



[← All Hooks](Hooks)
