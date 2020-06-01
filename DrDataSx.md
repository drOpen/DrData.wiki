### How to deserialize the XML file to the DDNode

```c#
using System.IO;
using DrOpen.DrData.DrDataSx;
using DrOpen.DrData.DrDataObject;

static void Main()
{
  var fs = new FileStream(@"c:\\node.xml", FileMode.Open, FileAccess.Read);
  var n = DrOpen.DrData.DrDataSx.DDNodeSxe.Deserialize(fs);
}
```