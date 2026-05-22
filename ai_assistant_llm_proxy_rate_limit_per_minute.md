
Filters the per-user LLM proxy request limit per minute.

Return 0 or a negative value to disable this guard.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_llm_proxy_rate_limit_per_minute',
    function(
        int $int,
        $user_id
    ) {
        // Your code here.
        return $int;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$int`
- `$user_id`

## Files

- [includes/class-llm-proxy.php:177](https://github.com/akirk/ai-assistant/blob/main/includes/class-llm-proxy.php#L177)
```php
apply_filters('ai_assistant_llm_proxy_rate_limit_per_minute', 60, $user_id)
```



[← All Hooks](Hooks)
