## Additional Enumerators

There are enumerators for ranges and integers, so you can now do

```cs
foreach(int i in 0..10){
  //do stuff
}
``` 
or
```cs
foreach(int i in array.Length){
  //do stuff array[i]
}
```
When using ranges limits from end of the collection will be interpreted as negative numbers (as ranges dont support negative values otherwise).

Additionally you can get enumerables from those types via the `.Iter()` method for extended LINQ shenanigans.

So with `(^5..10).Iter().Where(i => i%2 == 0)` you can all even numbers between -5(inclusive) and 10(exclusive).