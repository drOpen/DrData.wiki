```c#
var fs = new FileStream(@"c:\\node.xml", FileMode.Open, FileAccess.Read);
var n = DrOpen.DrData.DrDataSx.DDNodeSxe.Deserialize(fs);
```