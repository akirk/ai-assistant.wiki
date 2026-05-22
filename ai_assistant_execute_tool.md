
Lets extension modules execute tools outside the core switch.

Return null to leave the tool unhandled by the extension layer.

## Auto-generated Example

```php
add_filter(
   'ai_assistant_execute_tool',
    function(
        mixed $result = null,
        string $tool_name,
        array $arguments,
        string $permission,
        int $conversation_id = null,
        Executor $this
    ) {
        // Your code here.
        return null;
    },
    10,
    6
);
```

## Parameters

- *`mixed|null`* `$result` Extension result, or null to continue.
- *`string`* `$tool_name` Requested tool name.
- *`array`* `$arguments` Requested tool arguments.
- *`string`* `$permission` Effective AI Assistant permission level.
- *`int|null`* `$conversation_id` Conversation ID for tracking.
- *`Executor`* `$this` Executor instance.

## Files

- [includes/class-executor.php:94](https://github.com/akirk/ai-assistant/blob/main/includes/class-executor.php#L94)
```php
apply_filters(
            'ai_assistant_execute_tool',
            null,
            $tool_name,
            $arguments,
            $permission,
            $conversation_id,
            $this
        )
```



[← All Hooks](Hooks)
