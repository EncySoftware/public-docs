# <a id="STCustomPropTypes_IST_CustomDynamicArrayProp"></a> Interface IST\_CustomDynamicArrayProp

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("1864AC45-3EF7-423F-B07A-7EEADCD28201")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomDynamicArrayProp : IST_CustomProp
```

#### Implements

[IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomDynamicArrayProp_ArrayItemsCount"></a> ArrayItemsCount

```csharp
int ArrayItemsCount { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomDynamicArrayProp_PropType"></a> PropType

```csharp
TCustomPropType PropType { get; }
```

#### Property Value

 [TCustomPropType](STCustomPropTypes.TCustomPropType.md)

## Methods

### <a id="STCustomPropTypes_IST_CustomDynamicArrayProp_IsDynamicArray"></a> IsDynamicArray\(\)

```csharp
bool IsDynamicArray()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

