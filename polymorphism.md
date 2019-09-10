## ad hoc polymorphism （重载）
```ts
function add(x:string,y:string):string;
function add(x:number, y:number):number;


function add(x:string|number, y: number|string): number | string{
  if(typeof x === 'string'){
    return x + ',' + y;
  }else {
    return x.toFixed() + (y as number).toFixed();
  }
}
let x = add(1,2)
```
## parametric polymorphism （泛型）

## subtyping （子类型）

