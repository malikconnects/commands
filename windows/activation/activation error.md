# Error sample 1. 

## Error SSL/TLS Secure channel, irm iex error, not working in windows 8.1
```
irm : The request was aborted: Could not create SSL/TLS secure channel.
At line:1 char:1
irm command
   + CategoryInfo          : InvalidOperation: (System.Net.HttpWebRequest:HttpWebRequest) [Invoke-RestMethod], WebExc
   eption
   + FullyQualifiedErrorId : WebCmdletWebResponseException,Microsoft.PowerShell.Commands.InvokeRestMethodCommand
```
## Solution
`[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12`
  
---
