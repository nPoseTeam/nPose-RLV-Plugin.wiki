| Name | num | str | description |
| --- | --- | --- | --- |
| RLV_CORE | -8000 | cmd,target,params | sends a cmd to the RLV Core plugin |
| RLV_RESTRICTIONS_MENU | -8010 | cmd,target,params | sends a cmd to the RLV Restrictions Menu plugin |
| PLUGIN_PING | -8048 | Plugin internal name | sends a ping that a plugin should answer with a PLUGIN_PONG
| PLUGIN_PONG | -8049 | Plugin internal name | the reply to a PLUGIN_PING


# RLV_CORE
| cmd | target| params |
| --- | --- | --- |
| showMenu | avatar UUID<br/>%AVKEY%<sup>[1]</sup><br/>%VICTIM% | - |
| rlvCommand | avatar UUID<br/>%AVKEY%<sup>[1]</sup><br/>%VICTIM% | the RLV command to be send, replace the pipe symbol ("&#124;") with an slash ("/")<br/>DO NOT USE THE FOLLOWING COMMANDS (IN ANY VARIATION):<br/>!release, @clear, @unsit|
| release | avatar UUID<br/>%AVKEY%<sup>[1]</sup><br/>%VICTIM% | - |
| unsit | avatar UUID<br/>%AVKEY%<sup>[1]</sup><br/>%VICTIM% | - |
| addTime | avatar UUID<br/>%AVKEY%<sup>[1]</sup><br/>%VICTIM% | time in seconds |
| resetTime | avatar UUID<br/>%AVKEY%<sup>[1]</sup><br/>%VICTIM% | - |
| read | empty | a NC name with the rlvBaseRestrictions<sup>[2]</sup>
[1]: %AVKEY% can only be used in a LINKMSG/SATMSG/NOTSATMSG<br/>
[2]: defaut rlvBaseRestrictions are set to:<br/>
@unsit=n/@sittp=n/@tploc=n/@tplure=n/@tplm=n/@acceptpermission=add/@editobj:%MYKEY%=add

# RLV_RESTRICTIONS_MENU
| cmd | receiver | params |
| --- | --- | --- |
| showMenu | avatar UUID<br/>%AVKEY% | - |
