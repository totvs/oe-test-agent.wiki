Simulates a mouse click to an ```Progress OpenEdge``` message with ```VIEW-AS ALERT-BOX``` attributes.

## Parameters
|Attribute|Type|Name|
|-----------|------------|------------|
|```title```|```string```|Message title|
|```button``` |```OEButtons```|Button to be clicked|
|```timeout```**|```number```|Waiting timeout|

** optional parameters

This method returns a ```Promise``` with ```true``` value or with an ```Error``` instance depending if the command was successfully executed or not.

```typescript
oeAgent.alertClick('Question', OEButtons.YES);
```