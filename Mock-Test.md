###  Mock Constructor
Use Case 
In Construct don't create object for variable. if your create a variable from other method. if you mock and test your class, you must at first mock this method in constructor.

`Class First {`

    `private Second second;`

    `public First(int num, String str) {`
        `second = new Second(str);`
        `this.num = num;`
    `}`

    `... // some other methods`
`}`

if you test the class First, you must mock `second=new Second(str)`.

You can do the following Refactoring to avoid mock method of the contructor:
`class First {`


  `private Second second;`


  `public First(int num, Second second) {`

    `this.second = second;`

    `this.num = num;`

  `}`

  `// some other methods...`


`}`

### Mock method and return many results
// Mock the call of foo of any object to provide 2 results
when(mock.foo(any(), any())).thenReturn("result1", "result2");