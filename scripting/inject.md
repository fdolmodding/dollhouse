# Run code with `Inject`

[简体中文](inject.zh-Hans.md)

Use `Inject` when you want to do some work before or after a method, or at a specific spot inside it. Put the method’s name or full signature first, then tell Dollhouse where to run your handler. The handler returns `void` and can take as many of the method’s first parameters as it needs, including none. Keep their types, qualifiers, and reference directions in the same order.

| Argument | Meaning |
| --- | --- |
| `at` | Required. Use `"before"` or `"after"`. |
| `target` | Optional call name, such as `"GetBase"` or `"Scoring::GetBase"`. |
| `field` | Optional field name, such as `"Count"` or `"A_Counter::Count"`. Choose at most one of `target` and `field`. |
| `on` | Field access kind. Defaults to `"read"`. Use `"write"` for a store, including a direct compound assignment or increment. |
| `index` | Pick one matching call or field access in the original compiled method, counting from zero. Leave it out to use every match. There must be at least one. |

## Whole-method injection

Leave out `target` and `field` to work at the method boundary. Your `before` handler runs on the way in, and your `after` handler runs when the code inside it returns normally.

To skip the method from `before`, write `Return(value);`, or `Return();` if the target returns `void`. That ends the handler and skips everything inside its layer. A lowercase `return;` just leaves your handler and lets the call continue. If you need the method’s result, or the method returns a reference, use [`Wrap`](wrap.md). A whole-method `after` handler can neither read nor replace the result, and an early `Return(value)` needs a return value it can copy.

Changing a value parameter only changes your handler’s copy, but changes to a shared `&inout` parameter can reach the method or caller. To inspect an `&out` value after the call, use `Wrap`.

### Original class

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;
    int LastScore = 0;

    int Play(int Tokens)
    {
        Rounds += 1;
        return Tokens * 10;
    }
}
```

### Patch file

```angelscript
[Patch("A_Arcade")]
class TrackPlay
{
    [Inject("Play", at = "before")]
    void CheckTokens(int Tokens)
    {
        if (Tokens < 0)
            Return(0);
    }

    [Inject("Play", at = "after")]
    void RecordPlay(int Tokens)
    {
        LastScore = Tokens * 10;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int Rounds = 0;
    int LastScore = 0;

    int Play(int Tokens)
    {
        if (Tokens < 0)
            return 0;

        Rounds += 1;
        int Result = Tokens * 10;
        LastScore = Tokens * 10;
        return Result;
    }
}
```

Try `Play(-1)` and the `before` handler returns `0` before either field changes. With `Play(2)`, the method counts the round, then the `after` handler records `20` as the last score while the caller also gets `20`.

## Injection inside a method

Use `target` to run right before or after a call. An `after` handler runs before the outer method uses the result, even when a `WrapCall` skips the original call. Use `field` to run at a read or write instead. An expression such as `Count += 1` can match both because it reads `Count` and then writes it back.

Your handler still takes its parameters from the outer method. To work with the result of the selected call, use [`WrapCall`](wrap-call.md).

A short name is usually enough if the call or field belongs to the class you’re patching. For another class or namespace, use a qualified name. If a call name matches different overloads, choose the occurrence you want with `index`.

Inside a method, both `before` and `after` can use `Return(...)` to end the outer method. This only works at spots where the game can safely clean up its live values. For results returned on the stack, such as strings and structs, use [`Wrap`](wrap.md) to control the outer result.

### Original class

```angelscript
class A_Arcade : AActor
{
    int Calls = 0;
    int LastCount = 0;
    int Count = 0;

    int GetBase(int Tokens)
    {
        return Tokens * 10;
    }

    int Score(int Tokens)
    {
        int Base = GetBase(Tokens);
        Count += 1;
        return Base + 1;
    }
}
```

### Patch file

```angelscript
[Patch("A_Arcade")]
class TrackScore
{
    [Inject("Score", at = "after", target = "GetBase", index = 0)]
    void CountCalls()
    {
        Calls += 1;
    }

    [Inject("Score", at = "after", field = "Count", on = "write")]
    void RecordCount()
    {
        LastCount = Count;
    }
}
```

### Equivalent behavior

```angelscript
class A_Arcade : AActor
{
    int Calls = 0;
    int LastCount = 0;
    int Count = 0;

    int GetBase(int Tokens)
    {
        return Tokens * 10;
    }

    int Score(int Tokens)
    {
        int BaseResult = GetBase(Tokens);
        Calls += 1;
        int Base = BaseResult;
        Count += 1;
        LastCount = Count;
        return Base + 1;
    }
}
```

[Script patching introduction](README.md)
