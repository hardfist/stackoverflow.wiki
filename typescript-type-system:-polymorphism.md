## ad hoc polymorphism （重载）
js因为是动态类型，本身不需要支持重载，直接对参数进行类型判断即可，但是ts为了保证类型安全，支持了函数签名的类型重载，即多个overload signatures和一个implementation signatures

```ts
function add(x:string,y:string):string;
function add(x:number, y:number):number;


function add(x:string|number, y: number|string): number | string{
  if(typeof x === 'string'){
    return x + ',' + y;
  }else {
    return x.toFixed() + (y as number).toFixed(); 
   // 很不幸，ts暂时不支持对函数重载后续参数的narrowing操作，如这里对x做了type narrowing但是对y没有做narrowing，需要手动的y做type assert操作
   见https://github.com/Microsoft/TypeScript/issues/22609
  }
}
let x = add(1,2) // string
let y = add(2,3) // number
```
> 实现重载有几个注意点
* 因为implementation signatures对外是不可见的，当我们实现重载时，通常需要定义两个以上的overload signatures
```ts
function add(x:string,y:string):string;
function add(x:number, y:number):number;
function add(x:string|number|Function, y: number|string): number | string{
  if(typeof x === 'string'){
    return x + ',' + y;
  }else {
   return 1;
  }
}
let x = add(1,2)
let z = add(() => {},1) // 报错，implementation的signature不可见，即使implementation的signaure定义了function但是overload没定义，所以type check error
```
* implementation signature和 overload signature必须兼容，否则会 type check error
如下 [implementation 和 overload 不兼容](http://www.typescriptlang.org/play/#code/GYVwdgxgLglg9mABAQwCaoBQA8BcBnKAJxjAHMAaAT3yJNIEobiyBuAKFElgRXWxzAgAtgCMApoXKJqg0RMazxhdm1Udw0eEjSZcBZhWk5EiiQB99dRieFLEZxJbIBvNokQxgGKJQAOYuGBELEQAXnDEAHInUkj6V3d3QjEoEEIkEIBqKPJIxGzKdncAXzEAGzwxRASklLSkAEYixGK2VrKU4LDeTAbyACZ6IA)
```ts
function add(x:string,y:string):string;
function add(x:number, y:number):number; // 报错，implementation没有实现该overload signatue

function add(x:string, y: number|string): number | string{
  if(typeof x === 'string'){
    return x + ',' + y;
  }else {
   return 1;
  }
}
let x = add(1,2)
```
* overload signature的类型不会合并，只能resolve到一个
```ts
function len(s: string): number;
function len(arr: any[]): number;
function len(x: any) {
  return x.length;
}

len(""); // OK
len([0]); // OK
let t = Math.random() > 0.5 ? "hello" : [0]
len(t); // 这里的t是string|number[]但是仍然check error
```
因此这里就不要用重载了，直接用union type吧
```ts
function len(x: any[] | string) {
  return x.length;
}
let t = Math.random() > 0.5 ? "hello" : [0]
len(t); // 没问题了
```
因此多用union少用overload吧

### narrowing
当使用union来实现函数重载时，narrowing可以帮助我们保证我们的实现更加安全。

### algebraic data types && pattern match

## parametric polymorphism （泛型）
### higher kinked type & monad

### f-bounded polymorphism


## subtyping （子类型）
### depth subtyping
### width subtyping

## bounded parametric polymorphism


