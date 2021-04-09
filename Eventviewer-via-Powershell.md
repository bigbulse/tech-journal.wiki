Get-EventLog

   [-LogName] <String>

   [-ComputerName <String[]>]

   [-Newest <Int32>]

   [-After <DateTime>]

   [-Before <DateTime>]

   [-UserName <String[]>]

   [[-InstanceId] <Int64[]>]

   [-Index <Int32[]>]

   [-EntryType <String[]>]

   [-Source <String[]>]

   [-Message <String>]

   [-AsBaseObject]

   [<CommonParameters>]

## Example
`Get-EventLog -LogName "System" -After 4/9/21`