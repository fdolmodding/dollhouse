# `DHNiagara`

[简体中文](dhniagara.zh-Hans.md)

If you want to make a particle effect bigger, brighter, or faster without shipping a modified asset, `DHNiagara` can scale the curves inside it. You’ll need mod loader `1.6.0` or newer.

```angelscript
UObject DHNiagara::FindCurve(UObject Asset, const FString& Emitter, const FString& Name, const FString& Script = "UpdateScript");
bool DHNiagara::SetCurveScale(UObject Curve, float64 Scale);
float64 DHNiagara::GetCurveScale(UObject Curve);
```

| Function | Behavior |
| --- | --- |
| `FindCurve(Asset, Emitter, Name, Script)` | Finds a curve in a loaded Niagara system by the names of its emitter, script, and curve object. Returns `nullptr` if any of them is missing. |
| `SetCurveScale(Curve, Scale)` | Multiplies the curve’s original values by `Scale`. Returns `false` and logs the reason if the object isn’t a curve with sampled values or the scale isn’t above zero. |
| `GetCurveScale(Curve)` | Returns the scale currently in effect, or `1.0` for an unchanged curve. |

The scale always starts from the original values, so setting `2.0` twice still gives you twice the original. Pass `1.0` to take your mod’s scale back. If several mods scale the same curve, their scales are multiplied together, and `GetCurveScale` returns the product.

A curve belongs to its asset, so every effect that uses the asset changes with it. The change lasts until the game unloads the asset. If it’s loaded again later, set the scale again. For vector and color curves, all components are scaled, including alpha.

```angelscript
void EnlargeSparks(UNiagaraSystem Sparks)
{
    UObject Curve = DHNiagara::FindCurve(Sparks, "Sparks", "NiagaraDataInterfaceCurve_0");
    if (IsValid(Curve))
        DHNiagara::SetCurveScale(Curve, 2.5);
}
```

Replace `"Sparks"` and `"NiagaraDataInterfaceCurve_0"` with the emitter and curve names from the asset you’re changing. You can look them up by [browsing the game’s PAKs](../../assets/paks.md). The Simulated players server doesn’t draw particles, so `SetCurveScale` does nothing there and returns `true`.

[Script API introduction](README.md)
