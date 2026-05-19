
Filter the ability domains injected into the AI system prompt.

Returns an associative array mapping a plugin slug to a comma-separated list
of topic keywords. The AI is instructed to always use the `ability` tool for
these topics instead of generic tools like `run_php`, `find`, or `db_query`.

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

- [includes/class-settings.php:2903](https://github.com/akirk/ai-assistant/blob/main/includes/class-settings.php#L2903)
```php
apply_filters('ai_assistant_ability_domains', [])
```

- [includes/class-chat-ui.php:205](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L205)
```php
apply_filters('ai_assistant_ability_domains', [])
```



[← All Hooks](Hooks)
