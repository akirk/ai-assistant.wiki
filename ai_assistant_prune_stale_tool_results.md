
Filters whether resolved older compacted or oversized tool results
are pruned from future provider requests.

Small full results, such as loaded skills, ability schemas, and
concise errors, are retained as working context. The latest unconsumed
tool result is always kept so the model can react to it once.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_prune_stale_tool_results',
    function( bool $prune ) {
        // Your code here.
        return $prune;
    }
);
```

## Parameters

- *`bool`* `$prune` Whether to prune stale large tool results. Default true.

## Files

- [includes/class-chat-ui.php:395](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L395)
```php
apply_filters('ai_assistant_prune_stale_tool_results', true)
```



[← All Hooks](Hooks)
