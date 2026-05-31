
Filter the instructions injected into the AI context after an ability executes.

Use this to tell the AI how to present or act on the result it just received —
for example, which fields to render as links, how to format numbers, or what
follow-up actions to suggest.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_ability_instructions',
    function(
        string $instructions,
        string $ability_id,
        array $arguments,
        $result
    ) {
        // Your code here.
        return $instructions;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$instructions` Instructions to inject (empty string by default).
- *`string`* `$ability_id` The ID of the ability that was just executed, e.g. `my-plugin/get-invoice`.
- *`array`* `$arguments` The arguments passed to the ability by the AI.
- `$result` Other variable names: `mixed  $result       The value returned by the ability's execute_callback.`

## Files

- [includes/class-settings.php:3594](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L3594)
```php
apply_filters('ai_assistant_ability_instructions', '', $ability_id, (array) $sample_arguments, $result)
```

- [includes/class-executor.php:699](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L699)
```php
apply_filters('ai_assistant_ability_instructions', '', $ability_id, $arguments, $result)
```



[← All Hooks](Hooks)
