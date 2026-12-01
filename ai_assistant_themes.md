
Filters plugin-internal assistant presentation themes.

Themes are resolved from directories inside this plugin. This filter is
for plugin-owned registration and tests, not active WordPress theme
template overrides.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_themes',
    function( array<string,array<string,mixed>> $themes ) {
        // Your code here.
        return $themes;
    }
);
```

## Parameters

- *`array<string,array<string,mixed>>`* `$themes` Registered themes.

## Files

- [includes/class-assistant-themes.php:103](https://github.com/akirk/ai-assistant/blob/main/includes/class-assistant-themes.php#L103)
```php
apply_filters('ai_assistant_themes', $themes)
```



[← All Hooks](Hooks)
