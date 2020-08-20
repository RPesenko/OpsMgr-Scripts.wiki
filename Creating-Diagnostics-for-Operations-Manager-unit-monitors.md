# Use case scenarios for diagnostics in Operations Manager
Occasionally administrators may encounter an issue that has significant impact, but resolves itself before sufficient diagnostic information or telemetry can be collected to identify root cause.   The issue may also occur at off hours or during periods of reduced staffing where collecting important data or conducting an analysis of the issue may be delayed and loss of critical data is a significant risk.   Operations Manager has the native ability to run a command or script right when the unit monitor changes to an unhealthy state, collecting and recording critical diagnostic information required for analysis.

## Preparing the test environment
We can use the following script to create test events in the event log of the target agent.  You can change the event log, source and event ID as needed for testing, but this example will use the parameters indicated below.  Note: this script needs to be run from an elevated PowerShell session.

### Create trigger event in the event log
`   
<#Script to create events with parameters#>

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
### Create test unit monitor to alert on trigger event
1. From the SCOM console, go to the Authoring space and right click on 'monitors'.
1. Select 'New Monitor', 'Unit Monitor'.
1. From the Unit Monitor dialog, select 'Windows Events', 'Simple Event Detection', 'Timer Reset'.
1. Select an existing management pack or create a new one to save your test unit monitor in. Click 'Next'
1. Give the unit monitor an easy to recognize name and description (if you want).  
1. Target the 'Windows Server Operating System' class, but uncheck the box 'Monitor is enabled'.  We'll set up an override to turn this monitor on for our test server later.
1. On the next two screens, specify the event log, event id and source that you used in the sample script.
1. Leave the default time of 15 seconds for the auto reset state of the monitor. 
1. Keep the defaults for health state.
1. Check the box 'Generate alerts for this monitor'.  Keep all other defaults and click 'Create'.
1. After your unit monitor has been created, right click on it and choose 'Overrides', 'Override the monitor', 'For a specific object of class...'
1. Choose your test machine when prompted and check the override for 'enabled'. Set the value to 'True' and save the override.

## Simple diagnostic using the command line
This type of diagnostic can be used when a single command line diagnostic test is required. The diagnostic is simple to configure and runs under the context of the Microsoft Monitoring Agent.  The output, however, can only be displayed in Health Explorer when viewing the state change from healthy to unhealthy.
1. Open the properties of the unit monitor and choose the 'Diagnostic and Recovery' tab.
1. In the diagnostic section, click 'Add' and choose to add a diagnostic for Warning state.
1. For the type of task, select 'Run Command'
