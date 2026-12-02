# Change a field access with `ModifyField`

[简体中文](modify-field.zh-Hans.md)

Use `ModifyField` when you want a method to see a different field value or store a different result. In `[ModifyField("Method", field = "Count")]`, give the method’s name or full signature first, then name the required `field`. For a field on another class, use a qualified name such as `"A_Counter::Count"`.

By default the patch runs on reads. Set `on = "write"` for writes. If you want just one match, add `index = 0` for the first access of that kind in the original compiled method and count up from there. With no `index`, Dollhouse patches every match, and it needs at least one.

Give the handler a parameter and return value of the field’s type. It works with numbers, booleans, and enums. On a read, the expression sees the value you return. On a write, the handler gets the value the method was about to store and can send back a different one.

A direct assignment, a compound assignment, or an increment can write a field. Updating `Location.X`, calling `List.Add(...)`, or passing a field by reference doesn’t count as a write to the field itself.

### Original class

```angelscript
class A_Counter : AActor
{
    int Count = 2;

    void Tick()
    {
        Count += 1;
    }
}
```

### Patch file

```angelscript
[Patch("A_Counter")]
class DoubleRead
{
    [ModifyField("Tick", field = "Count", on = "read")]
    int ScaleCount(int Value)
    {
        return Value * 2;
    }
}
```

### Equivalent behavior

```angelscript
class A_Counter : AActor
{
    int Count = 2;

    void Tick()
    {
        Count = Count * 2 + 1;
    }
}
```

Say `Count` starts at `2`. This read patch doubles what `Tick()` sees, so it adds `1` to `4` and stores `5`. If you set `on = "write"`, `Tick()` computes `3` first and the handler doubles that to `6`.

[Script patching introduction](README.md)
