
Filter welcome tips keyed by first URL path component.

Top-level keys should be actual route components the integrating plugin
renders. A key of `my-apps` matches `/my-apps/`, `/my-apps/?tab=one`, and
`/my-apps/item/`, but not `/my-apps-other/`. Values may be a single tip
string or an array of tip strings.

Keep tips broad and user-facing. Route-specific or dynamic behavior belongs
in ability descriptions, annotations, and post-execution instructions.

## Example

```php
add_filter( 'ai_assistant_welcome_tips', function ( $tips ) {
    $tips['cookbook'] = [
        'Ask me to make a recipe vegan, low carb, or gluten-free.',
        'Missing an ingredient? Ask me for substitutions.',
    ];
    return $tips;
} );
```

## Parameters

- *`array<string,string|array<int|string,string>>`* `$tips` Tips keyed by URL component.
- *`array<string,mixed>`* `$context` Current UI context.

## Returns

`array<string,string|array<int|string,string>>` Filtered tips.

## Files

- [includes/class-chat-ui.php:505](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L505)
```php
apply_filters('ai_assistant_welcome_tips', [], $context)
```



[← All Hooks](Hooks)
