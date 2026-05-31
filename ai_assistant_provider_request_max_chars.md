
Filters the approximate serialized request budget used before an LLM
provider call.

If compacted messages still exceed this local budget, older history
may be trimmed from the outgoing request while the saved conversation
remains intact.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_provider_request_max_chars',
    function( int $chars ) {
        // Your code here.
        return $chars;
    }
);
```

## Parameters

- *`int`* `$chars` Maximum provider request size in characters. Default 163840.

## Files

- [includes/class-chat-ui.php:360](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L360)
```php
apply_filters('ai_assistant_provider_request_max_chars', 160 * 1024)
```



[← All Hooks](Hooks)
