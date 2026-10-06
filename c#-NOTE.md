Welcome to the c#wiki!
## Foreach
* Sætningen foreach giver en enkel, ren måde at gentage elementerne i en matrix på.
```csharp
string[] names = { "Rowena", "Robin", "Bao" };
foreach (string name in names)
{
    Console.WriteLine(name);
}
```
Example
```csharp
int[] inventory = { 200, 450, 700, 175, 250 };
int sum = 0;
foreach (int items in inventory)
{
    sum += items;
}

Console.WriteLine($"We have {sum} items in inventory.");
```
```csharp
int[] inventory = { 200, 450, 700, 175, 250 };
int sum = 0;
int bin = 0;
foreach (int items in inventory)
{
    sum += items;
    bin++;
    Console.WriteLine($"Bin {bin} = {items} items (Running total: {sum})");
}
Console.WriteLine($"We have {sum} items in inventory.");
```
```csharp 
output
*Bin 1 = 200 items (Running total: 200)
*Bin 2 = 450 items (Running total: 650)
*Bin 3 = 700 items (Running total: 1350)
*Bin 4 = 175 items (Running total: 1525)
*Bin 5 = 250 items (Running total: 1775)
*We have 1775 items in inventory.
```

 #  Nested foreach loop
A foreach loop placed inside another foreach loop. Each time the outer loop moves one step, the inner loop runs completely from start to end.

```csharp
foreach (string location in locations)      // outer 
{
    Console.WriteLine(location);

    foreach (int result in samples)         // inner 
    {
        Console.WriteLine(result);
    }
}
```
