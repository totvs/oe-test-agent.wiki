Selects one or more records in the informed database table during the test execution.

## Parameters
|Attribute|Type|Name|
|-----------|------------|------------|
|```table```|```string```|Table name|
|```where``` |```string```|Query's where clause|

This method returns a ```Promise``` with a ```TEMP-TABLE``` JSON result returned by the executed query or an ```Error``` instance if the command counldn't be executed.

```typescript
it('should query the new departments', () => {
  oeAgent.query('Department', 'DeptCode = "PRC" OR DeptCode = "HRM"').then((result: any) => {
    // result:
    // {
    //   'Department': [{
    //     'DeptCode': 'PRC',
    //     'DeptName': 'Purchasing'
    //   },{
    //     'DeptCode': 'HRM',
    //     'DeptName': 'HR Management'
    //   }]
    // }
    expect(result['Department'].length).toBeGreaterThan(0);
  });
});
```