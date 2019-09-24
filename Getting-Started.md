To get started with AssetIcons, locate or create a `ScriptableObject` that you would like to have a custom icon.

Simply add the `AssetIconAttribute` to a field that you would like to represent the icon.

```csharp
[CreateAssetMenu]
public class ItemInformation : ScriptableObject
{
    [AssetIcon]
    public Sprite ItemIcon;
}
```
