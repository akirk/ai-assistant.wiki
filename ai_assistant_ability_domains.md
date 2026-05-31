
Filters ability domain keywords exposed to the browser runtime.

These domains help the assistant route plugin-specific topics to the
`ability` tool instead of generic file or database inspection.

## Example

```php
add_filter( 'ai_assistant_ability_domains', function ( $domains ) {
    $domains['my-plugin'] = 'invoices, billing, payments, clients';
    return $domains;
} );
```

## Parameters

- *`array<string,string>`* `$domains` Map of plugin slug => comma-separated topic keywords.

## Returns

`array<string,string>` The filtered domains map.

## Files

- [includes/class-settings.php:3465](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L3465)
```php
apply_filters('ai_assistant_ability_domains', [])
```

- [includes/class-chat-ui.php:435](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L435)
```php
apply_filters('ai_assistant_ability_domains', [])
```



[← All Hooks](Hooks)
