### How to deserialize the XML file to the DDNode

```c#
using System.IO;
using DrOpen.DrData.DrDataSx;
using DrOpen.DrData.DrDataObject;

static void Deserialize()
{
    using (var fs = new FileStream("c:\\node.xml", FileMode.Open, FileAccess.Read))
    {
        var n = DDNodeSxe.Deserialize(fs);
    }
}
```