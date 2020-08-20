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
1. Give the Diagnostic a simple name and keep all other defaults. Click Next.
1. In the full path to file, just copy the example as given (full path to ping.exe)
1. Provide the FQDN of the management server in the parameters dialog.  Click Create. Click Ok.   
   Note: the parameters dialog provides a pop-up dialog with all the properties of the monitor target and the host object.  These properties can be used as variables to pass to the command line as parameters, if needed.

When you create the event, you should see the alert in the SCOM console and you can review the state change in Health Explorer.   You should also be able to see the diagnostic's output in Health Explorer if you review the details of the state change event from healthy to unhealthy.  You can configure this diagnostic with any command available to the default action account of the agent, which is typically LocalSystem.

## Simple diagnostic using Windows PowerShell
This type of diagnostic can be used when you need to run a more comprehensive set of diagnostics, or you need to make the data available for operators that don't have access to the SCOM console to view health explorer.  This diagnostic also runs on the agent under the default agent action account credentials.
1. Create a PowerShell script that will generate diagnostic data you are interested in.  Test the script to make sure it runs on the version of PowerShell installed on the agent managed computer.  A sample script is provided below.
1. Open the properties of the unit monitor you created and choose the 'Diagnostic and Recovery' tab.
1. In the diagnostic section, click 'Add' and choose to add a diagnostic for Warning state.
1. For the type of task, select 'Run Command'
1. Give the Diagnostic a simple name and keep all other defaults. Click Next.
1. In the full path to file, type: '%SYSTEMROOT%\SYSTEM32\WINDOWSPOWERSHELL\V1.0\POWERSHELL.EXE'   
  Note: This is the default path for all versions of Windows Powershell, even though it has V1.0 in the path.  
1. Provide the full path to the PowerShell script (in double quotes) in the parameters dialog.  
   Note that the path to the script can be a local path or network share as long as LocalSystem can access the file.
1. Click Create. Click Ok.   

When you create the event, you should see the alert in the SCOM console and you can review the state change in Health Explorer.   You will not be able to see the script's output in Health Explorer, but you will see if it was successfully run.

### Sample PowerShell diagnostic script
This is a sample diagnostic that runs "IPCONFIG /ALL" and the cmdlets "Get-NetTCPSetting" and "Get-NetTCPConnection".  The output from all three commands is sent to a text file named "NetDiag.log" in the folder "C:\test."  Any number of cmdlets or tests can be added to this script with the test output sent to the WriteTo-LogFile function.  The test description and test output are the two parameters that this function takes.
   
`   
$DiagFolder = "C:\Test"   
$DiagFile = $DiagFolder +"\"+ "NetDiag.Log"  

Function WriteTo-Logfile() {  
param(  
    [String] $DiagTest,  
    $DiagOutput = " "  
)  
    "==================" | Out-File -FilePath $DiagFile -Encoding UTF8 -Append  
    $DiagTest | Out-File -FilePath $DiagFile -Encoding UTF8 -Append  
    $DiagOutput | Out-File -FilePath $DiagFile -Encoding UTF8 -Append  
}  

<# Log diagnostic details for Server #>  
"Start Logging for $env:COMPUTERNAME" | Out-File -FilePath $DiagFile -Encoding UTF8   
WriteTo-Logfile "Start time:" (Get-Date).ToString()  
WriteTo-Logfile "[IPConfig Information]" (ipconfig /all)  
WriteTo-Logfile "[TCP Settings]" (Get-NetTCPSetting)  
WriteTo-Logfile "[TCP Connections]" (Get-NetTCPConnection)  
`  




