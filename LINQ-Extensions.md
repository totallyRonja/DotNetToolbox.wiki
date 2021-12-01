## Adjacents

The Pair and Triplet methods transform enumerables into enumerables that have 2 or 3 adjacent elements packed into tuples, similar to `enumerable.Zip(Enumerable.Skip(1))`, but without possible multiple enumeration.

```cs
int[] arr = {0, 1, 2, 3};
Console.WriteLine(string.Concat(arr.Pair())); // {(0, 1), (1, 2), (2, 3)}
Console.WriteLine(string.Concat(arr.Triplet())); // {(0, 1, 2), (1, 2, 3)}
```