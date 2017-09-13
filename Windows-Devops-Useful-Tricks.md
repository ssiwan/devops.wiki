### **.Net Versions**
There is an easier way to get the exact version .NET version installed on your machine from a cmd prompt. 

Open the command prompt (i.e Windows + R → type "cmd").
Type the following command, all on one line:
_* reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\NET Framework Setup\NDP"_
(This will list all the .NET versions.)
If you want to check the latest .NET 4 version.
Type following instruction, on a single line:
_* reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\full" /v version_

## **How to: Enable Windows PowerShell**

Visual Studio 2010 Other Versions 
You must enable Windows PowerShell before you install the Best Practices Analyzer tool for Team Foundation Server. On a computer that is running Windows Server 2008, you use Server Manager to enable Windows PowerShell. On a computer that is running Windows Server 2003, you must first download Windows PowerShell from the Microsoft Download Center.
Required Permissions
To perform this procedure, you must be a member of the Administrators security group on the computer on which you will install the Best Practices Analyzer tool for Team Foundation Server.
To enable Windows PowerShell to the server
Log on to the computer on which you will install the Best Practices Analyzer tool for Team Foundation Server.
Open the Start menu, click All Programs, click Administrative Tools, and then click Server Manager.
Server Manager appears.
Click Features, click Add Features, click Administrative Tools, and then click Server Manager.
The Add Features Wizardappears.
Select the Windows PowerShell check box, and then click Next.
On the Confirm Installation Selections page, click Install.
Click Close after the installation has completed.
Close Server Manager.


**Get-executionpolicy**
- The Get-ExecutionPolicy cmdlet gets the execution policies for the current session.
The execution policy is determined by execution policies that you set by using Set-ExecutionPolicy and the Group Policy settings for the Windows PowerShell execution policy. The default value is Restricted.
