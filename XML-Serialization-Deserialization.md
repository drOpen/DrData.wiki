## XML Serialization/Deserialization
```c#
using System.IO;
using DrOpen.DrData.DrDataSx;
using DrOpen.DrData.DrDataObject;
```

### How to serialize the DDNode to the XML file

```c#
static void Serialize()
{
    var n = new DDNode("my favorite node");
    using (var fs = new FileStream("node.xml", FileMode.Create, FileAccess.Write))
    {
        n.Serialize(fs);
    }
}
```
### How to deserialize the XML file to the DDNode

```c#
static void Deserialize()
{
    using (var fs = new FileStream("c:\\node.xml", FileMode.Open, FileAccess.Read))
    {
        var n = DDNodeSxe.Deserialize(fs);
    }
}
```