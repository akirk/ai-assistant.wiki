## Auto-generated Example

```php
add_filter(
   'ai_assistant_ability_instructions',
    function(
        string $value,
        $ability_id,
        $sample_arguments,
        $result
    ) {
        // Your code here.
        return $value;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$value`
- `$ability_id`
- `$sample_arguments`
- `$result`

## Files

- [includes/class-settings.php:4107](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L4107)
```php
apply_filters('ai_assistant_ability_instructions', '', $ability_id, (array) $sample_arguments, $result)
```



[← All Hooks](Hooks)
