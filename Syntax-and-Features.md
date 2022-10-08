## Syntax
Here's a Hello World project:

```
let main() {
    print("Hello, World!");
}
```

## Functions
Functions in Cowl are first-class and can be higher-order. Functions are functionally equivalent to other variables. They can be passed around, referenced, and returned. Cowl also supports currying.

```
let add_three(x: int32): int32 {
    return 3 + x;
}

let add_two_nums(x: int32, y: int32): int32 {
    return x + y;
}

let main() {
    let x = add_three;
    print(x(2));

    let y = add_two_nums(_, 8);
    print(y(3));

    let z(a: int32, b: int32) {
        return x(a) + y(b);
    }
    print(z(1, 4));
}
```
```
Result:
5
11
16
```

Here we show add_three and add_two_nums both being passed around as variables. First we show that x can be run. Second, we show currying with y. Supplying a function with an underscore _ as a parameter means we leave that parameter blank. The result can then be saved to a function and run later. Thirdly, we show that functions can capture their environment (the function z captures functions x and y from its scope), and then can use those variables in its definition.

Functions must have explicitly typed parameters. Function parameters cannot be dynamically typed and will not be inferred. Likewise a function's return type must also be explicitly stated, or exempted if there is no return value. To specify a function type in a parameter or return type, refer to this example:

```
let double(n: int32): int32 {
    return n*2;
}

let construct(func: int32->int32): int32->int32->int32 {
    let add_to(n: int32, m: int32): int32 {
        return func(n) + m;
    }
    return add_to;
}

let main() {
    let x = construct(double);
    print(x(3, 4));
}
```
```
Result:
10
```

In the above example, function types are stated, and we show a higher-order function in use. In the main function, the variable x has an inferred type, but we can explicitly specify its type if we want to.
