---
title: Generics Package
parent: Experimental Packages
has_toc: false
exclude_from_docs:
  - HelloWorldModule
indexed_from: 1.0.0.0
permalink: /tB/Packages/Contributed/Generics/
---

# Generics Package
{: .no_toc }

**Author:** mansellan. **TWINSERV version:** 1.0.0.0. See also the [1.1 preview](#version-11-preview), [1.2 list preview](#version-12-list-preview), [1.3 dictionary preview](#version-13-dictionary-preview), [1.4 stack and queue preview](#version-14-stack-and-queue-preview), [1.5 set preview](#version-15-set-preview), [1.6 sorted dictionary preview](#version-16-sorted-dictionary-preview) and [1.7 typed collection preview](#version-17-typed-collection-preview).

The **Generics** contributed package provides seven tuple classes, **TupleOf1** to **TupleOf7**. A tuple is a read-only object that holds one to seven values, called its items, each of a type given when the tuple is declared.

A tuple lets a function return several values at once, without a user-defined type declared for the purpose or **ByRef** parameters for the results. Each class is a [generic class](../../../../Features/Language/Generics): **TupleOf2(Of Long, String)** holds a **Long** and a **String**, and its **Item1** and **Item2** properties return them with those types. The classes follow .NET's **System.Tuple** classes, and their source comments are taken from .NET's, under the MIT licence. The package uses the MIT licence.

<!-- test: compile PspCallbackA_DelegateHasNoReturnType, compile PspCallbackW_DelegateHasNoReturnType, compile PspCallback_DelegateHasNoReturnType, compile EnumerateMetafileProc_DelegateHasNoReturnType, compile InspectHSTRINGCallback_DelegateHasNoReturnType, compile InspectHSTRINGCallback2_DelegateHasNoReturnType -->
> [!NOTE] 1.0.0.0, BETA 1063
> Version 1.0.0.0 fails to build on BETA 1063. It embeds the **WinDevLib** package, version 8.9.518.0, through **WinDevLibImpl**, and six of WinDevLib's [**Delegate**](../../../Core/Delegate) declarations are a **Function** with no **As** clause. twinBASIC reports each with TB0003, *Datatype has not been explicitly declared so will default to Variant*, and WinDevLib's own settings make TB0003 an error.

```tb check_build check_run
Dim t As TupleOf3(Of String, Long, Date) = New TupleOf3(Of String, Long, Date)("Ada", 36, #12/10/1815#)
Debug.Print t.Item1        ' Ada
Debug.Print t.Item2        ' 36
Debug.Print Year(t.Item3)  ' 1815
```

## Version 1.7 typed collection preview

TypedCollection(Of T) requires a local build of Generics 1.7.0.0.

If you already use a Collection of strings, change the declaration from
`Dim names As New Collection` to `Dim names As New TypedCollection(Of String)`.
Keep your existing position and key lookups. Each value now has a declared type.

```tb
Dim names As New TypedCollection(Of String)
names.Add "Ada", Key:="A"
names.Add "Jo", Before:="A"
names.Add "Sam", Key:="S", After:=2
Dim found As String
If names.TryGet("a", found) Then Debug.Print found   ' Ada
If names.TryGet(1, found) Then Debug.Print found     ' Jo
If Not names.TryGet("missing", found) Then Debug.Print found   ' still Jo
```

Use TryGet when a missing entry is ordinary. It returns False and leaves
the destination unchanged. A stored zero, empty string or Nothing is a
successful lookup. Use Set to assign an object returned by Item. Pass the
destination directly to TryGet, including for objects.

**Naming note** — `TypedCollection` is a temporary name and may change in a
future release. Use `TypedCollection(Of T)` for now. On Betas 1046 and 1063,
`Collection(Of Long)` can silently create the built-in untyped Collection.

### Positions and keys

A numeric position starts at 1. A string such as "1" always denotes a key.
KeyCompareMode defaults to vbTextCompare. Change it to vbBinaryCompare
while there are no keyed entries. Unkeyed entries can stay in place.
Omit Key for an unkeyed entry. A null string pointer (including vbNullString)
also means omitted. A literal "" supplies an empty key.

Supply either Before or After, by position or key. A duplicate key raises
457. Supplying both selectors raises 5. The native index also handles
Before equal to Count + 1 and After equal to 0 on a non-empty collection.

### Members and costs

The native Collection holds Long slot numbers. The values live in a separate
typed array. Only the Item selector and optional Before and After use Variant.
Use a Long or String for Remove and TryGet to select the intended overload.

Here n counts entries and c is allocated slot capacity. The time column gives
the wrapper cost **in addition to** the listed native operation. The native
implementation determines the cost of key lookup and positional access.
Costs assume constant-time value copies.

| Member | Behaviour | Native work | Additional time |
| --- | --- | --- | --- |
| Count | Include unkeyed entries. | Count | O(1) |
| Add(Item, [Key], [Before], [After]) | Insert or append. | Add and Count | O(1) amortised, O(n) on growth |
| Item(Index) | Read by position or key. Missing position raises 9, missing key raises 5. | Item | O(1) |
| Exists(Key) | Test a string key. | Exists | O(1) |
| TryGet(position, dest) | Copy a value if the position exists. | Count and at most one Item | O(1) |
| TryGet(key, dest) | Copy a value if the key exists. | Exists and at most one Item | O(1) |
| Remove(Index) | Remove by position or key. Remaining positions close up. | Item and Remove | O(1) |
| Clear | Release all entries and backing arrays. | Clear | O(c) worst case |
| KeyCompareMode | Read or set the native string comparison mode. | KeyCompareMode | O(1) |
| KeyCountHint | Read or set an estimate for the number of keys. | KeyCountHint | O(1) |
| Keys() | String snapshot of keys only. | Keys | O(n) worst case for copying |
| Items() | Typed snapshot of all values in collection order. | One traversal | O(n) |
| For Each | Visit a snapshot of values. | One traversal and n snapshot appends | O(n) setup, O(1) per step |

Non-empty Items arrays start at zero. Check Count before taking array bounds.
Keys omits unkeyed entries, so its indexes need not line up with Items.
For Each captures the values when the loop starts. Changes to the original
collection do not change that loop. Object snapshots retain references
until released. Use a named array when iterating an object snapshot.

### Object references in the 1.7 preview

Declare the receiving type explicitly. Use the constructors when a type argument
is a class or interface from your project. Imported generic factories can
produce TB5079 for these types on Betas 1046 and 1063.

```tb
Dim person As Customer, found As Customer
Set person = New Customer
Dim saved As Maybe(Of Customer) = New Maybe(Of Customer)(True, person)
Dim absent As Maybe(Of Customer) = New Maybe(Of Customer)(False, Nothing)
Dim cleared As Maybe(Of Customer) = New Maybe(Of Customer)(True, Nothing)
Dim reply As Result(Of Customer, String) = New Result(Of Customer, String)(True, person, "")
If saved.TryGet(found) Then Debug.Print found Is person
If Not absent.TryGet(found) Then Debug.Print found Is person
If cleared.TryGet(found) Then Debug.Print found Is Nothing
Set found = reply.Value
```

Here Customer is a class in your project. The three checks print True.
An absent Maybe leaves found untouched. A present Nothing clears it.
Result retains only the selected side. Use Set to read an object property
and pass the destination directly to TryGetValue or TryGetError.
Tuples retain references in the same way. No object is cloned.

## Version 1.6 sorted dictionary preview

SortedDictionary(Of K, V) requires a local build of Generics 1.6.0.0.

Use Dictionary to visit entries in the order you added them. Use
SortedDictionary to visit them in key order, even after a rename.

```tb
Dim scores As New SortedDictionary(Of String, Long)
scores.Add "Jo", 10&
scores("Sam") = 20&
scores("Ada") = 30&
Dim pair As KeyValuePair(Of String, Long)
For Each pair In scores
    Debug.Print pair.Key, pair.Value
Next
```

The loop prints Ada, Jo and Sam with their respective scores of 30, 10 and 20.
Use `Exists` to check membership or `TryGet` to retrieve a value in one search.

### Ordering and key identity

Strings use binary comparison by default. Numbers and dates use natural order.
False precedes True. Pass an ICompare(Of K) to the constructor for a different
order. Object keys require one (error 5). The comparer replaces both hashing
and equality. There is no separate CompareMode.

A zero comparison means the same key. For example, with a case-insensitive
comparer, assigning a score to "ADA" updates the existing "Ada" entry and
keeps the original spelling. Use `scores.Key("Ada") = "ADA"` to change the
spelling explicitly. Use Set for object assignments. Keep the fields used
to order an object key stable while it is stored. Changing the dictionary
from its own comparison raises error 5.

### Members and costs

Here n counts live entries and c is allocated capacity. Costs assume constant
time for each comparison and copy. String comparisons also depend on the
length of the common prefix. The AVL tree doubles its storage when full.

| Member | Behaviour | Time |
| --- | --- | --- |
| New([SortOrder]) | Create an empty dictionary. | O(1) |
| SortOrder | Supplied comparer, or Nothing for built-in ordering. | O(1) |
| Count | Number of distinct keys. | O(1) |
| Add(Key, Item) | Insert once. A duplicate raises 457. | O(log n) amortised, O(n) on growth |
| Item(Key) Get | Default member. A missing key raises 32811. | O(log n) |
| Item(Key) Let / Set | Replace the value or insert a new entry. | O(log n) amortised, O(n) on growth |
| Exists(Key) | Test for a matching key. | O(log n) |
| TryGet(Key, dest) | On a miss return False and leave dest unchanged. | O(log n) |
| Key(OldKey) Let / Set | Rename and restore order. Missing raises 32811, conflict raises 457. | O(n) |
| Remove(Key) | Release one entry. Missing raises 32811. | O(log n) |
| RemoveAll | Release storage and retain the comparer. | O(c) worst case |
| Keys() | Typed keys in comparison order. | O(n) |
| Items() | Typed values in matching key order. | O(n) |
| Pairs() | Read-only key/value pairs in key order. | O(n) |
| For Each | Visit a snapshot of pairs in key order. | O(n) setup, O(1) per step |

Snapshots use O(n) extra space. Non-empty arrays start at zero. Check Count
before using array bounds on an empty result. Snapshots retain references
to objects. Later changes to those objects are visible through the references.

Key assignment plans the new order before rebuilding the tree. This takes
O(n) temporary space and keeps the original entry intact if comparison fails.

## Version 1.5 set preview

Set(Of T) and SortedSet(Of T) require a local build of Generics 1.5.0.0.

Use a set when each value should appear only once. The name works without
brackets. In the assignment below the first Set is the BASIC statement.

```tb
Dim developers As New Set(Of String)
Dim testers As New Set(Of String)
developers.Add "Ada"
developers.Add "Jo"
testers.Add "Jo"
testers.Add "Sam"
Dim everyone As Set(Of String)
Set everyone = developers.Union(testers)
Dim person As String, output As String
For Each person In everyone
    Debug.Print person
    output = output & person & " "
Next
```

The loop visits Ada, Jo and Sam. Jo belongs to both groups and appears
once in the result. The original sets still have two members each.

### Membership and iteration

Add returns True when it inserts a new value. A duplicate returns False
and retains the original entry. Remove returns False for a missing value.
Contains tests membership. Count returns the number of members. Clear
releases them while keeping the comparison settings.

For Each visits a snapshot in insertion order. Items() returns a zero-based
typed snapshot, or an unallocated array when empty. Assign object snapshots
to a named array and Erase it when finished. Removing and re-adding a value
puts it last. A set has no positional Item member.

### Operations on two sets

Each of the first four operations creates an independent set and leaves both
inputs unchanged. References to objects are shared. The left input supplies
the order and spelling for its members. Additional right-hand members follow
in their original order.

| Expression | Result for the example |
| --- | --- |
| developers.Union(testers) | Ada, Jo, Sam |
| developers.Intersect(testers) | Jo |
| developers.Difference(testers) | Ada |
| developers.SymmetricDifference(testers) | Ada, Sam |
| developers.IsSubsetOf(everyone) | True |
| everyone.IsSupersetOf(testers) | True |
| developers.Overlaps(testers) | True |

A set is a subset and superset of itself. An empty set is a subset of every
set and overlaps none.

### Equality

Strings default to vbBinaryCompare. Set CompareMode to vbTextCompare
while empty for case-insensitive matching. Objects use COM identity by
default. Nothing is a valid member. For custom equality, pass an
IKeyRule(Of T) to the constructor. KeyRule returns that instance.

Both operands must use the same comparison mode and the same rule instance
or both use built-in comparison. Mismatches raise error 5. A missing set
reference raises error 91. Results retain the comparison settings.

Hash distribution affects lookup cost. Text mode and non-integral numeric
or date keys use linear search by default. Removal rebuilds the index.

### SortedItems and SortedSet

Suppose three employees arrive in this order. Smith has ID 63, Jones has
ID 17 and a second Smith has ID 42. You need to print the staff by surname.

| Collection and comparison | IDs in display order | Why |
| --- | --- | --- |
| List sorted by surname | 17, 63, 42 | A list accepts duplicates and sorts stably. |
| Set.SortedItems by surname | 17, 63, 42 | The objects are distinct. A tie preserves insertion order. |
| SortedSet by surname | 17, 63 | The second Smith compares equal to the first. |
| SortedSet by surname, then ID | 17, 42, 63 | The ID breaks the tie. |

A surname and ID order allows the same ID under two different surnames.
Use a Dictionary keyed by ID if that field must be unique.

### An occasional sorted snapshot

```tb
Dim tags As New Set(Of String)
tags.Add "zebra"
tags.Add "ant"
Dim view() As String
view = tags.SortedItems()
Debug.Print view(0)  ' ant
view = tags.Items()
Debug.Print view(0)  ' zebra
```

Pass an ICompare(Of T) to SortedItems for a custom order. It never decides
membership. A stable merge sort creates a separate array in O(n log n)
time and O(n) space. Objects are shared references. When at least two
objects need sorting, supply a comparer or the call raises error 5.

### Maintaining order

```tb
Dim scores As New SortedSet(Of Long)
scores.Add 30&
scores.Add 10&
scores.Add 20&
Debug.Print scores.Min, scores.Max
Dim score As Long
For Each score In scores
    Debug.Print score
Next
```

The loop visits 10, 20, 30. Add returns False for a duplicate and leaves
the first representative in place. Contains and Remove also match by
comparison. Remove returns False for a missing member. Count reports the
number of distinct members. Clear empties the set and retains its order.

Min and Max return the first and last members in comparison order. Each
raises error 9 when empty. Items() returns a zero-based typed snapshot or
an unallocated array if empty. For Each visits a snapshot in the same order.
Assign object arrays to named variables before iteration.

The AVL tree keeps Contains, Min and Max logarithmic. Insertion and removal
follow logarithmic paths. Occasional array growth copies the storage and
removed slots are reused. A snapshot takes linear time and space.

### Choosing the order

Built-in string order is binary, numbers and dates ascend, and False comes
before True. Use New SortedSet(Of T)(SortOrder:=rule) to supply ICompare(Of T).
Object sets require a rule at construction. SortOrder returns that instance
or Nothing for built-in ordering. The same defaults apply to SortedItems.

Compare must return a negative Long, zero or a positive Long according to
the order of the arguments. Use a consistent, transitive comparison. Handle
Nothing explicitly if it can be a member. Avoid subtracting arbitrary IDs
because the result may overflow. Do not change a sort field or the comparer
while an entry is stored. Remove the entry first, edit it, then add it again.

SortedSet supports the same algebra and relationship tests
as Set. Both operands must be SortedSets with built-in order or share the
same comparer instance. A mismatch raises error 5. A missing operand raises
error 91. Results preserve the comparer and enumerate in comparison order.
When both operands contribute equivalent members to Union or Intersect, the
left member wins.

## Version 1.4 stack and queue preview

Stack(Of T) and Queue(Of T) require a local build of Generics 1.4.0.0.

Use a stack to undo the most recent action first. Use a queue to process
work in arrival order. Both allow duplicate entries and Nothing.

```tb
Dim undo As New Stack(Of String)
Dim pending As New Queue(Of String)
undo.Push "first"
undo.Push "second"
pending.Enqueue "first"
pending.Enqueue "second"
Dim lastAction As String = undo.Pop()
Dim nextJob As String = pending.Dequeue()
Debug.Print lastAction, nextJob
```

The output is second, then first. Pop and Dequeue remove the returned
entry. Peek reads the same entry without removing it.

| Operation | Stack | Queue |
| --- | --- | --- |
| Add an entry | Push Item | Enqueue Item |
| Read and remove | Pop() | Dequeue() |
| Read only | Peek() | Peek() |
| Remove if available | TryPop(dest) | TryDequeue(dest) |
| Read if available | TryPeek(dest) | TryPeek(dest) |
| Snapshot order | Newest first | Oldest first |

On an empty collection, Peek, Pop and Dequeue raise error 9. The Try
methods return False and leave dest untouched. A successful call returns
True even for zero, an empty string or Nothing.

```tb
Dim jobs As New Queue(Of String)
jobs.Enqueue "invoice"
jobs.Enqueue "receipt"
Dim job As String
Do While jobs.TryDequeue(job)
    Debug.Print job
Loop
```

Count is the number of entries. Clear releases the entries and storage.
Items() returns a zero-based typed snapshot in removal order, or an
unallocated array if empty. For Each visits a snapshot in the same order
without consuming entries. Mutating the source during a loop does not
alter that traversal. Object snapshots retain references to the original
objects. Assign object arrays to a named variable and Erase it when done.

Both collections use typed arrays. Queue wraps around to reuse vacated
slots. Adding takes amortised constant time. Reading or removing one
entry takes constant time. Snapshots take linear time and extra space.

## Version 1.3 dictionary preview

This section requires a local build of Generics 1.3.0.0.

Choose Dictionary when you look up items by a key. For Each yields a
read-only pair for each entry, in insertion order. This differs from
Scripting.Dictionary, which enumerates keys.

```tb
Dim scores As New Dictionary(Of String, Long)
scores.Add "Alice", 10&
scores("Bob") = 20&
Dim pair As KeyValuePair(Of String, Long)
For Each pair In scores
    Debug.Print pair.Key, pair.Value
Next
```

### Reading and writing

Add rejects an existing key with error 457. The default Item property
inserts or replaces on assignment. Use Set for object values. A missing
read raises 32811 without creating an entry. Use Exists to check membership
or TryGet to retrieve the item in one lookup.

```tb
Dim score As Long
If scores.TryGet("Alice", score) Then Debug.Print score
scores.Key("Alice") = "Ada"
scores.Remove "Bob"
Debug.Print scores.Count
scores.RemoveAll
```

TryGet returns False on a miss and leaves its destination unchanged.
A stored zero or Nothing is a successful lookup. Key renames an entry
without changing its position. Use Set for object keys. A conflicting
target raises 457. Removing or renaming an absent key raises 32811.
RemoveAll preserves comparison settings.

### Choosing what to enumerate

Keys(), Items() and Pairs() return independent zero-based typed snapshots
in matching order. An empty dictionary returns unallocated arrays.
For keys alone, loop over scores.Keys(). For object arrays, including
Pairs(), use a named array to avoid temporary reference retention on
Betas 1046 and 1063.

```tb
scores("Alice") = 10&
Dim saved() As KeyValuePair(Of String, Long)
saved = scores.Pairs()
For Each pair In saved
    Debug.Print pair.Key, pair.Value
Next
Set pair = Nothing
Erase saved
```

Each direct loop and Pairs() allocate one pair per entry at snapshot time.
Later changes to the dictionary do not change those pairs. Object members
retain the same references, so edits to an object's fields remain visible.
The dictionary stores keys and items separately. Ordinary lookup and the
Keys and Items snapshots create no pairs.

### Comparison and cost

String keys default to vbBinaryCompare. Set CompareMode to vbTextCompare
before inserting for case-insensitive comparison. Assigning a mode on a
non-empty dictionary, with non-string keys, with a custom rule or with
an unsupported mode raises error 5.

The optional KeyRule constructor argument accepts IKeyRule(Of K).
Implement Hash(ByVal Key As K) As Long and Equal(ByVal First As K,
ByVal Second As K) As Boolean. Equal keys must have equal hashes. Keep
both results stable while the key is stored. Modifying the dictionary
from a key rule raises error 5.

Object keys use COM identity. Two interfaces on the same instance find
the same entry, even after fields change. Separate instances with matching
fields remain distinct. Nothing is a valid key. For equality by a business
identifier, use that identifier as the key or supply a custom rule.

Binary strings, object references, Boolean, Byte, Integer and Long keys use hash buckets.
With well-distributed hashes, lookup takes constant time on average apart
from processing the key itself. Text comparison and other
numeric or date keys use a single chain by default, so lookup is linear.
A custom rule can supply a faster compatible hash. Removal and renaming
rebuild the index in linear time. Snapshots use linear time and space.

### How Hash and Equal work together

A dictionary uses the Long returned by **Hash** to narrow the search to one group of entries, called a bucket. Entries in the same bucket can have different hashes. If two keys have the same full hash, **Equal** decides whether they represent the same entry. For example, the preview's binary string hash returns 2112 for both `"Aa"` and `"BB"`. Both can be stored because they compare unequal.

**Equal keys must always return the same hash.** Otherwise a lookup may skip the entry before it calls **Equal**. For fixed-width part numbers, a rule that ignores trailing spaces should apply **RTrim$** to both strings before binary comparison and to the key before hashing. Use the same helper for both operations. Leave **CompareMode** unset when supplying a custom rule.

Use the built-in rule unless you need different equality or have measured a lookup problem. Choose a hash that spreads real keys across buckets. Using only the length of a fixed-width code puts all those codes in one bucket. Avoid changing fields used by a key rule while that key is stored.

## Version 1.2 list preview

**List(Of T)** requires a local build of Generics 1.2.0.0.

A mutable, unkeyed list with one-based positions. The default Item member
supports both reading and assignment. Use Set for an object reference.

```tb
Dim names As New List(Of String)
names.Add "Bob"
names.Add "Ada", Before:=1
names.Add "Carol", After:=2
names(2) = "Alice"
Dim position As Long = names.Find("Carol")
If position <> 0 Then names.Remove position
names.Sort
Dim word As String
For Each word In names
    Debug.Print word
Next
```

| Member | Behaviour |
| --- | --- |
| Count | Number of entries, including duplicates. |
| Add Item, [Before], [After] | Append by default. Use one named position to insert relative to an existing entry. The second argument is Before. There are no keys. |
| Item(Index), Remove Index | Read, replace or remove at positions 1 through Count. Removal closes the gap. |
| Find(Value), Contains(Value) | First matching position or 0, and Boolean membership. Both use the same equality rule. |
| Clear | Release all entries and storage. The list is reusable. |
| Items() | Independent zero-based typed array of live entries. Empty lists return an unallocated array. Object references are copied, not cloned. |
| Sort | Stable ascending merge sort. Equal entries keep their relative order. |

Invalid positions raise error 9. The optional insertion arguments reserve
&H80000000 for omission. Supplying both positions raises error 5.

### Comparison rules

Strings use vbBinaryCompare. Numbers and dates use their natural order.
False precedes True. Objects compare by identity, including Nothing. Sorting
two or more objects without a sort order raises error 5.

Pass an implementation of IEqual(Of T) as EqualityRule or ICompare(Of T)
as SortOrder to the constructor. Each is optional and independent. Both
methods take two ByVal arguments of type T. Equal returns Boolean. Compare
returns a negative Long, zero or a positive Long for less, equal or greater.
This example orders strings by length while keeping binary equality.

```tb
[COMCreatable(False)]
Public Class ByLength
    Implements ICompare(Of String)
    Public Function Compare(ByVal a As String, ByVal b As String) As Long Implements ICompare(Of String).Compare
        Return Len(a) - Len(b)
    End Function
End Class
```

```tb
Dim rule As New ByLength
Dim labels As List(Of String) = New List(Of String)(SortOrder:=rule)
labels.Add "pear"
labels.Add "fig"
labels.Add "plum"
labels.Sort
Debug.Print labels(1), labels(2), labels(3)  ' fig pear plum
```

A comparison callback must not change the list. Such writes raise error 5.
Sort compares positions before reordering entries, so a failed comparison
leaves the order unchanged.

### Iteration and cost

Appending takes amortised constant time. Lookup by position is constant time.
Search, insertion and removal are linear in the worst case. Sort uses
O(n log n) comparisons and O(n) workspace.

For Each takes a fresh Collection snapshot at loop entry, including for
nested loops. Later changes to the list do not affect that traversal.
This costs O(n) time and space before the first item, even on early exit.
Storage is typed. Only the COM enumeration path uses a Collection.
For a stable list, use a counted loop over Item to avoid the copy.

For a typed snapshot, assign Items() to a named array. On Betas 1046 and
1063, looping directly over a temporary object array can retain references
after the procedure returns. Erase the named array when finished and release
the loop variable if it still holds a reference.

```tb
Dim view() As String
view = names.Items()
For Each word In view
    Debug.Print word
Next
Erase view
```

The tested list types are Boolean, Byte, Integer, Long, Single, Double,
Currency, Date, String and class references. UDTs and arrays as T
are outside this preview's contract.

## Version 1.1 preview

The [1.1.0.0 source](https://github.com/imojenisys/twin-generics/tree/dc5d6306bc09c57413ae42692e75f05828065036) keeps the **Generics** package ID and removes the example module and the embedded **WinDevLibImpl** and **WinDevLib** packages. The examples in this section require a local build of 1.1.0.0. The TWINSERV release 1.0.0.0 only provides the tuple classes.

Use **Maybe** when a value may be absent. Use **Result** when the caller also needs to know why an operation failed. Both are read-only classes. Supply the type arguments explicitly, including the type of the branch you are not returning.

### Declare the receiving variable explicitly

On BETA 1046 and 1063, type inference at the call site can silently produce incorrect values with an imported generic factory. In a consumer with no declaration of the concrete type, `Dim count = Some(42&)` can yield zero and a false **HasValue**. On BETA 1063 the same problem occurs with **As Any** and even with explicit type arguments on the factory alone.

Write `Dim count As Maybe(Of Long) = Some(Of Long)(42&)`. For **Result**, declare both type arguments on the variable. An unrelated declaration of the same concrete type elsewhere in the project can mask the failure.

### Maybe(Of T)

**Some(Of T)** wraps a value. **None(Of T)()** creates an empty **Maybe**. A variable set to **Nothing** has no object on which to call **HasValue** or **TryGet**.

```tb
Dim count As Maybe(Of Long) = Some(Of Long)(0)
Dim missing As Maybe(Of Long) = None(Of Long)()
Dim n As Long = 7
Debug.Print count.HasValue       ' True
Debug.Print missing.TryGet(n)    ' False
Debug.Print n                    ' 7
Debug.Print count.TryGet(n)      ' True
Debug.Print n                    ' 0
```

**HasValue** is true even when the stored value is zero, **False** or an empty string. **TryGet** returns **True** and copies a present value to its **ByRef** argument. On **False** the argument keeps its previous value.

### Result(Of T, E)

**Success(Of T, E)** takes a value of type *T*. **Failure(Of T, E)** takes an error of type *E*. **IsSuccess** tells which branch is present.

```tb
Dim valid As Result(Of Long, String) = Success(Of Long, String)(443)
Dim invalid As Result(Of Long, String) = Failure(Of Long, String)("Invalid port")
Dim port As Long
Dim message As String
If valid.TryGetValue(port) Then Debug.Print port             ' 443
If invalid.TryGetError(message) Then Debug.Print message     ' Invalid port
```

**TryGetValue** and **TryGetError** return **False** and leave the destination unchanged when the requested branch is absent. Declare the destination with the exact type of that branch.

### Direct access

Read **Value** or **ErrorValue** directly when you already know which branch is present. Requesting an absent value raises a run-time error.

| Property | Condition | Package constant | Error number |
|:---------|:----------|:-----------------|:-------------|
| **Maybe.Value** | Empty | **MissingValue** | `vbObjectError + 1001` |
| **Result.Value** | Failure | **FailedResult** | `vbObjectError + 1002` |
| **Result.ErrorValue** | Success | **SuccessfulResult** | `vbObjectError + 1003` |

The tested types for **Maybe** and **Result** are **Boolean**, **Byte**, **Integer**, **Long**, **Single**, **Double**, **Currency**, **Date** and **String**. Object references require the [1.7 constructor examples](#object-references-in-the-17-preview). Nested primitives, arrays and user-defined types remain outside the tested scope.

### Four-item tuples

Version 1.1 restores the fourth type parameter of **TupleOf4**. All four items are available through read-only properties.

```tb
Dim bounds As TupleOf4(Of Long, Long, Long, Long) = New TupleOf4(Of Long, Long, Long, Long)(10, 20, 650, 500)
Debug.Print bounds.Item3 - bounds.Item1  ' 640
Debug.Print bounds.Item4 - bounds.Item2  ' 480
```

## Syntax

**New TupleOf***n* **(Of** *T1* [ **,** *T2* ... ] **) (** *item1* [ **,** *item2* ... ] **)**

*tuple*.**Item***k*

*n*
: The number of items, 1 to 7. Each number has a class of its own, from **TupleOf1** to **TupleOf7**.

*T1*, *T2* ...
: The types of the items, one for each item, in order. All *n* must be given. [Types of the items](#types-of-the-items) lists the types that work.

*item1*, *item2* ...
: *required* The values of the items, one for each type, in the same order. The parameters are **ByRef**; see [Creating a tuple](#creating-a-tuple).

*tuple*
: An object expression that evaluates to a tuple.

*k*
: The number of an item, 1 to *n*.

**Item***k* returns the *k*th item, of type *Tk*. The properties are read-only: an item is set only when the tuple is created, and nothing changes it afterwards. The classes have no other members.

| Class | Type parameters | Properties |
|:------|:----------------|:-----------|
| **TupleOf1** | *T1* | **Item1** |
| **TupleOf2** | *T1*, *T2* | **Item1**, **Item2** |
| **TupleOf3** | *T1* to *T3* | **Item1** to **Item3** |
| **TupleOf4** | *T1* to *T4* in 1.1 | **Item1** to **Item4** in 1.1. See [the 1.0 limitation](#tupleof4). |
| **TupleOf5** | *T1* to *T5* | **Item1** to **Item5** |
| **TupleOf6** | *T1* to *T6* | **Item1** to **Item6** |
| **TupleOf7** | *T1* to *T7* | **Item1** to **Item7** |

There is no class for eight or more items. The package's source holds one, **TupleOfN**, as comments only.

## Creating a tuple

[**New**](../../../Core/New) creates a tuple and passes the items to the class's constructor. The **As New** form of **Dim** takes no arguments, so a tuple is created with **New** and assigned to a variable declared with the tuple's type:

```tb check_build check_run
Dim size As TupleOf2(Of Long, Long)
Set size = New TupleOf2(Of Long, Long)(640, 480)
Debug.Print size.Item1 * size.Item2  ' 307200
```

A function that returns a tuple declares the tuple's type as its return type:

```tb check_build slot=file
Module GenericsMinMaxDemo
    ' Returns the smallest and the largest value of an array.
    Public Function MinMax(values() As Double) As TupleOf2(Of Double, Double)
        Dim lo As Double = values(LBound(values))
        Dim hi As Double = lo
        Dim i As Long
        For i = LBound(values) + 1 To UBound(values)
            If values(i) < lo Then lo = values(i)
            If values(i) > hi Then hi = values(i)
        Next
        Return New TupleOf2(Of Double, Double)(lo, hi)
    End Function

    Public Sub Report()
        Dim data(2) As Double
        data(0) = 4.5
        data(1) = -2
        data(2) = 9
        Dim r As TupleOf2(Of Double, Double) = MinMax(data)
        Debug.Print "Smallest:"; r.Item1; " Largest:"; r.Item2
    End Sub
End Module
```

<!-- test: compile NewWithoutDeclaration -->
> [!NOTE] BETA 1063
> **New** with a generic class from a package compiles only when some declaration in the project or the package names the same class with the same type arguments. A variable declared with the tuple's type is such a declaration. Without one, `Dim t As Any = New TupleOf2(Of String, Long)("a", 2)` fails with TB5074, *Could not bind to parameterized constructor of class 'TupleOf2'*, and so does **New** assigned to an **Object** or **Variant** variable or passed as an argument. A generic class declared in the project's own code is not affected. Assign the tuple to a variable of its own type first; that variable can then be assigned to an **Object** or **Variant** variable, through which the items are read late-bound:
>
> ```tb check_build check_run
> Dim t As TupleOf2(Of String, Long) = New TupleOf2(Of String, Long)("width", 640)
> Dim o As Object
> Set o = t
> Debug.Print o.Item1; o.Item2  ' width 640
> ```

<!-- test: compile ByteVariableForLongItem -->
The constructor's parameters are declared without **ByVal**, so they are **ByRef**. A variable passed for an item must have the item's type exactly: a **Byte** variable passed for a **Long** item fails with TB5001, *cannot coerce type 'Byte' to [ByRef] 'Long'*. A literal or any other expression is converted as usual, so wrap such a variable in a conversion function. The tuple keeps a copy of each value, and a later change to the variable does not change the tuple:

```tb check_build check_run
Dim b As Byte = 200
Dim t As TupleOf1(Of Long) = New TupleOf1(Of Long)(CLng(b))
b = 1
Debug.Print t.Item1  ' 200
```
<!-- /test -->

## Reading the items

Each item is read through its **Item** property, which returns it with the type it was declared with. An **Object** or **Variant** variable that holds a tuple reads the items late-bound, through the same names. A tuple is an object, so it is assigned with [**Set**](../../../Core/Set), and a variable that has not been assigned one is **Nothing**. Two tuples with equal items are still two objects: [**Is**](../../../Core/Is) compares the objects themselves, so the items are compared one by one. [**TypeName**](../../../Modules/Information/TypeName) returns the class's name without its type arguments:

```tb check_build check_run
Dim a As TupleOf2(Of Long, String) = New TupleOf2(Of Long, String)(1, "x")
Dim b As TupleOf2(Of Long, String) = New TupleOf2(Of Long, String)(1, "x")
Debug.Print TypeName(a)                              ' TupleOf2
Debug.Print a Is b                                   ' False
Debug.Print a.Item1 = b.Item1 And a.Item2 = b.Item2  ' True
```

Unlike .NET's tuples, the classes have no method that compares two tuples or converts one to a string.

## Types of the items

An item can have any numeric type, **String**, **Boolean**, **Date**, **Currency** or **LongPtr**.

<!-- test: compile VariantTypeArgument -->
Three kinds of type cannot be used:

- **Variant.** twinBASIC refuses **Variant** as a type argument: TB5124, *Cannot pass Variant datatype as a generic specifier, use a more explicit type instead*.
- **Object types.** A tuple cannot hold an object, another tuple included; see the first note below.
- **Arrays**, such as **Long()**.
<!-- /test -->

> [!NOTE] 1.0.0.0
> The constructor stores each item with `=`, not with **Set**, so creating a tuple of an object type fails. For **Object**, which compiles, **New** raises run-time error 91, *Object variable or With block variable not set*, even when the item passed is **Nothing**. A class whose default member takes an argument, such as **Collection**, fails to compile, with TB5092 *Missing argument 'Index'* reported in the package's source.

<!-- test: bug generic-array-type-argument-crash -->
> [!WARNING] BETA 1063
> A tuple type with an array as a type argument, such as `TupleOf1(Of Long())`, crashes the compiler wherever it is written: in a declaration, a parameter, a function's result type or after **New**. The compiler restarts and crashes again, so nothing in the project compiles until the line is removed. The same happens with a generic class declared in a project's own code.

## TupleOf4

<!-- test: compile TupleOf4FourTypeArguments -->
> [!NOTE] 1.0.0.0
> In version 1.0.0.0, **TupleOf4** cannot be used. The package declares it with three type parameters, `TupleOf4(Of T1, T2, T3)`, but its fourth item uses a fourth, *T4*, which is not declared. With four type arguments, a declaration fails with TB5124, *Too many generic specifiers*. With three, the package's source fails with TB5079, *Unrecognized datatype symbol 'T4'*. A project that does not use **TupleOf4** is not affected. For four values, use **TupleOf5** and leave its last item unused.

## See Also

- [Generics](../../../../Features/Language/Generics) -- generic classes, procedures and types in twinBASIC
- [Parameterized class constructors](../../../../Features/Advanced/Classes-and-Modules#parameterized-class-constructors) -- the **Sub New** that each tuple class declares
- [New](../../../Core/New) operator -- creates an object, passing arguments to its constructor
