Tests if an application exists with the informed title.

> Heads up! This method will consider all opened application in the OS.

## Parameters
|Attribute|Type|Name|
|-----------|------------|------------|
|```title```|```string```|Window title|
|```timeout```**|```number```|Waiting timeout|

** optional parameters.

This method returns a ```Promise``` with ```true``` value if the informed windows exists, otherwise will return with a ```false``` value.

```typescript
expect(oeAgent.windowExists('Question')).toBeTruthy();
```