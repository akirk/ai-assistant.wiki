
Filters the maximum number of consecutive tool-call rounds for
coding workflows.

Coding workflows often need more read/edit/verify iterations than
ordinary site questions.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_tool_round_limit_coding',
    function( int $rounds ) {
        // Your code here.
        return $rounds;
    }
);
```

## Parameters

- *`int`* `$rounds` Maximum coding tool-call rounds. Default 50.

## Files

- [includes/class-chat-ui.php:445](https://github.com/akirk/ai-assistant/blob/main/includes/class-chat-ui.php#L445)
```php
apply_filters('ai_assistant_tool_round_limit_coding', 50)
```



[← All Hooks](Hooks)
