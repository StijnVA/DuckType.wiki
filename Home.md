Welcome to the DuckType wiki!

Getting started

`using System;`
`using DuckType.Core.Smart;`

`namespace DuckType.HelloWorld`
`{`
    `class Program`
    `{`
        `static void Main(string[] args)`
        `{`
            `var duck = new { Msg = "Hello World" }.DuckType<IDuck>();`

            `Print(duck);`
        `}`

        `private static void Print(IDuck duck)`
        `{`
            `Console.WriteLine(duck.Msg);`
        `}`
    `}`

    `public interface IDuck`
    `{`
        `string Msg { get; set; }`
    `}`
`}`