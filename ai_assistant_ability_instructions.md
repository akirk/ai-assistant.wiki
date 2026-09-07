
Filter the instructions injected into the AI context after an ability executes.

Use this to tell the AI how to present or act on the result it just received —
for example, which fields to render as links, how to format numbers, or what
follow-up actions to suggest.

## Example

```php
add_filter( 'ai_assistant_ability_instructions', function ( $instructions, $ability_id, $args, $result ) {
    if ( 'my-plugin/get-invoice' === $ability_id && ! empty( $result ) ) {
        $instructions = 'Present the invoice total in bold. Link the invoice number using the url field.';
    }
    return $instructions;
}, 10, 4 );
```

## Parameters

- *`string`* `$instructions` Instructions to inject (empty string by default).
- *`string`* `$ability_id` The ID of the ability that was just executed, e.g. `my-plugin/get-invoice`.
- *`array`* `$arguments` The arguments passed to the ability by the AI.
- `mixed` $result       The value returned by the ability's execute_callback. Other variable names: `$result`

## Returns

`string` Instructions string, or empty string for no instructions.

## Files

- [includes/class-executor.php:760](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L760)
```php
apply_filters('ai_assistant_ability_instructions', '', $ability_id, $arguments, $result)
```

- [includes/class-settings.php:3988](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L3988)
```php
apply_filters('ai_assistant_ability_instructions', '', $ability_id, (array) $sample_arguments, $result)
```



[← All Hooks](Hooks)
