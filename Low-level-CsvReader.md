In namespace `WojciechMikołajewicz.CsvReader` you have low level `CsvReader` class. It can be used to read csv document node by node.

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
All of the above methods return a version of the node struct. All node structs have NodeType enum and value of the node in one of three forms.

Node type is one of three values: `Cell`, `NewLine` or `EndOfStream`.