Creates one or more records in the informed database table during the test execution.

## Parameters
|Attribute|Type|Name|
|-----------|------------|------------|
|```table```|```string```|Table name|
|```data``` |```Object```| ```TEMP-TABLE``` like JSON with the record(s) data|

This method returns a ```Promise``` with ```true``` value or with an ```Error``` instance depending if the command was successfully executed or not.

```typescript
it('should create a new department', () => {
  const data = {
    Department: [
      {
        DeptCode: 'PRC',
        DeptName: 'Purchasing'
      },
      {
        DeptCode: 'HRM',
        DeptName: 'HR Management'
      }
    ]
  };

  expect(oeAgent.create('Department', data)).toBe(true);
});
```
