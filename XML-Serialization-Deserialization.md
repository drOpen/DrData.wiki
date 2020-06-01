## XML Serialization/Deserialization
```c#
using System.IO;
using DrOpen.DrData.DrDataSx;
using DrOpen.DrData.DrDataObject;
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