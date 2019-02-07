Creates one or more records in the informed database table during the test execution.

## Parameters
|Attribute|Type|Name|
|-----------|------------|------------|
|```table```|```string```|Table name|
|```data``` |```Object```| ```TEMP-TABLE``` like JSON with the record(s) data|

This method returns a ```Promise``` with ```true``` value if the command was successfully executed or, if not, a ```Promise``` with an ```Error``` object instance.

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
