## Auto-generated Example

```php
add_filter(
   'ai_assistant_ability_instructions',
    function(
        string $,
        $ability_id,
        $arguments,
        $result
    ) {
        // Your code here.
        return $;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$`
- `$ability_id`
- `$arguments`
- `$result`

## Files

- [includes/class-executor.php:1191](https://github.com/akirk/ai-assistant/blob/fix-extract-hooks-workflow/includes/class-executor.php#L1191)
```php
apply_filters('ai_assistant_ability_instructions', '', $ability_id, $arguments, $result)
```



[← All Hooks](Hooks)
