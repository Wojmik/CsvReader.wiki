In namespace `WojciechMikołajewicz.CsvReader` you have low level `CsvReader` class. It can be used to read csv document node by node, forward only.

To create `CsvReader` object you have to provide `System.IO.TextReader` object (csv nodes will be read from it) and optionally `CsvReaderOptions` like this:
```C#
using var textReader = new StreamReader(path, Encoding.UTF8, true);
using var csvReader = new CsvReader(textReader, new CsvReaderOptions() { DelimiterChar = '\t', });
```
And from now on you can read csv nodes using one of those three methods:
```C#
var memorySequenceNode = await csvReader.ReadNextNodeAsMemorySequenceAsync();
var memoryNode = await csvReader.ReadNextNodeAsMemoryAsync();
var stringNode = await csvReader.ReadNextNodeAsStringAsync();
```
All of the above methods return a version of the node struct. All node structs have `NodeType` enum and value of the node in one of three forms.

Node type is one of three values: `Cell`, `NewLine` or `EndOfStream`.

If node type is a `Cell` you can get value of the cell.

# `ReadNextNodeAsMemorySequenceAsync` method

This method returns a `MemorySequenceNode` type which is the most low level csv node representation.
```C#
public readonly struct MemorySequenceNode
{
    public readonly MemorySequenceSpan MemorySequence;

    public readonly NodeType NodeType;
}
```
`MemorySequence` field is a view of an internal buffer containing csv cell value. It hasn't to be a continuous memory region and escape characters haven't been rid off of it but you have positions of escape characters in `SkipCharPositions` field.
```C#
public readonly struct MemorySequenceSpan
{
    public readonly MemorySequencePosition<char> StartPosition;

    public readonly MemorySequencePosition<char> EndPosition;

    public readonly IReadOnlyList<MemorySequencePosition<char>> SkipCharPositions;

    public int CharsCount { get; }

    public int CopyDataTo(Span<char> destination);
}
```
As you can see it is very raw format. You can use it if you can process cell content by chunks without a need to copy anything or when you just want to copy cell content to a continues memory region provided by you. `MemorySequenceSpan` contains two very useful members to help with that second task.

`int CharsCount` property contains the final chars count of the csv cell (after removal escape characters).

`int CopyDataTo(Span<char> destination)` method allows you to copy cell content to a continuous memory region provided by you and returns number of chars copied.

So all you need to do is to create char buffer of `CharsCount` length and call `CopyDataTo` method providing that buffer as a parameter. Suddenly all the complexity disappears.

You have to be aware of `MemorySequenceNode` is a view to an internal buffer so it is valid only till next call of one of three ReadNextNodeAs... methods.

# `ReadNextNodeAsMemoryAsync` method

This method returns a `MemoryNode` type.
```C#
public readonly struct MemoryNode
{
    public readonly ReadOnlyMemory<char> Data;

    public readonly NodeType NodeType;
}
```
If `NodeType` is a `Cell`, in `Data` field you have a value of that cell as a final continuous memory region with escape characters already rid off.

It is very useful if you want to read something of a cell and you have to have it in a continuous memory region but not necessarily as a string. For example you can pass `Data` as a parameter in `int.Parse` method.

The best thing is - it avoids allocating new memory and also avoids any memory movements. In most cases `Data` is just a view of internal buffer containing a csv cell content without any modifications. Only if a cell contains escape characters, they are removed by sliding memory. Only if a cell is spread between two internal buffers it is moved to a single internal buffer. Only if a cell is to big to fit a single internal buffer, new memory is allocated and content is copied to that new memory.

Because of that, the `MemoryNode` is valid only till next call of one of three ReadNextNodeAs... methods.

# `ReadNextNodeAsStringAsync` method

This method returns `StringNode` type.
```C#
public readonly struct StringNode
{
    public readonly string Data;

    public readonly NodeType NodeType;
}
```
If `NodeType` is a `Cell`, in `Data` field you have a final string with cell content. It is the most expensive method because it always allocate (with exception of empty cells). Try to use `ReadNextNodeAsMemoryAsync` method instead if it is possible.

# Changing `MemorySequenceSpan` to `ReadOnlyMemory<char>`

Use
```C#
public ReadOnlyMemory<char> MemorySequenceAsMemory(in MemorySequenceSpan memorySequenceSpan)
```
method to change `MemorySequenceSpan` read into a `ReadOnlyMemory<char>`. After calling this method, original `MemorySequenceSpan` is not valid anymore. Returned `ReadOnlyMemory<char>` is only valid till next call of one of three ReadNextNodeAs... methods.

# Changing `MemorySequenceSpan` to `string`

Use
```C#
public string MemorySequenceToString(in MemorySequenceSpan memorySequenceSpan)
```
method to change `MemorySequenceSpan` read into a `string`.
