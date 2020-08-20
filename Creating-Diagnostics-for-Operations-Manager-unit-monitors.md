# Use case scenarios for diagnostics in Operations Manager
Occasionally administrators may encounter an issue that has significant impact, but resolves itself before sufficient diagnostic information or telemetry can be collected to identify root cause.   The issue may also occur at off hours or during periods of reduced staffing where collecting important data or conducting an analysis of the issue may be delayed and loss of critical data is a significant risk.   Operations Manager has the native ability to run a command or script right when the unit monitor changes to an unhealthy state, collecting and recording critical diagnostic information required for analysis.

## Preparing the test environment
We can use the following script to create test events in the event log of the target agent.  You can change the event log, source and event ID as needed for testing, but this example will use the parameters indicated below.  Note: this script needs to be run from an elevated PowerShell session.

`<#Script to create events with parameters#>

<#Define the event log and your custom event source #>   
$evtlog = "Application"    
$source = "TestEventScript"    
$evtID = 5555   
$ComputerName = "Computer.Domain.Local"    
$timestamp = (get-date)    
   
<# Load the event source to the log if not already loaded. This will fail if the event source is already assigned to a different log.#>   
if ([System.Diagnostics.EventLog]::SourceExists($source) -eq $false) {   
	 [System.Diagnostics.EventLog]::CreateEventSource($source, $evtlog)    
}    
   
<#function to create the events with three parameters #>   
<# This example will create an Informational event#>   
function CreateParamEvent ($evtID, $param1, $param2, $param3) {     
	$id = New-Object System.Diagnostics.EventInstance($evtID,1); #INFORMATION EVENT     
	 #$id = New-Object System.Diagnostics.EventInstance($evtID,1,2); #WARNING EVENT    
	 #$id = New-Object System.Diagnostics.EventInstance($evtID,1,1); #ERROR EVENT    
	$evtObject = New-Object System.Diagnostics.EventLog; 
	$evtObject.Log = $evtlog;  
	$evtObject.Source = $source;  
	$evtObject.WriteEvent($id, @($param1,$param2,$param3))  
}  

<# Command line to call the function and pass whatever you like #>   
<# This example passes the description with variables as the first parameter#>   
<# Parameters 2 and 3 are the variables that will be substitued in the description#>   
CreateParamEvent $evtID "The server $ComputerName logged an event at $timestamp" $ComputerName $timestamp
`

## Simple diagnostic using native VB scripting
