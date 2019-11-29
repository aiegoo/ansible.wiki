# Windows event viewer

> windows log, control event

old events and logs may be deleted by accessing the event viewer entering <code>event viewer</code> on the cmd and by clicking on the said links on the right pane. But control events can't be directly deleted by the same method but through admin cmd with 
<code>wevtutil.exe cl "Application" & wevtutil.exe cl "Security" & wevtutil.exe cl "Setup" & wevtutil.exe cl "system"</code>

<br> 
<code> for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"</code>


