Your Name goes here - Charlie Froelich
SYS-140
Week 12 Lab 1
Date Goes Here - 10/20/2020

Processes
**Process Explorer**
 
Sometimes it is necessary to look at what is happening with processes that are running on Windows.  Viewing the CPU processes and determine which ones are using the most memory is a very common task.  Some rogue malware may use a lot of CPU but those are the aggressive Fake AV and ransomware.  The malware written by professionals may not be so easily detected or use hardly any CPU.  Spambots can send dozens of emails in a few seconds without any noticeable performance problems.

There have been times when an svchost.exe process was using 99% of the CPU at startup, but there were about 30 svchost processes running. How do you tell what is really going on? Process Explorer is a great tool to use.

Preparation:
 
Download Process explorer on your Windows 10 VM

Run Process Explorer with administrative rights in your Windows 10 VM. Answer the following questions (1 point each):
_Which process (other than System Idle) is using the most CPU? How much is it using?_
The process that is using the most CPU other than System Idle is, ironically, Process Explorer itself.
_Which Process is using the most memory (Private Bytes and Working Set combined)? How much of each?_
The process that is using the most memory is Google Chrome. It is using 463,512 K private bytes and 395,380 K working set.
_What are “Private Bytes” and “Working Set?”  How are those relevant to the question in this assignment?_
Private bytes are what an app has actually allocated, and include page-file usage. Working set is the non-paged bytes, and memory-mapped files.
_CITE the source(s) where you found the response to the question above._
https://stackoverflow.com/questions/1984186/what-is-private-bytes-virtual-bytes-working-set#:~:text=Private%20Bytes%20are%20what%20your,Private%20Bytes%20and%20standby%20list.
_What options does Process Explorer offer that Task Manager does not?_
 It has the search option to find a handle or DLL, and shows the process ID of each process. In addition, shows the command line and path of everything as long as you hover over what you want to see.

**Autoruns**
 
There are a lot of programs that autostart when you load Windows.  Some are required, but others are loaded by the manufacturer that you didn’t even know existed.

Malware, the garden variety kind, will put itself into the startup folder so it can be reactivated on a reboot so this tool is useful for capturing that information..

Preparation:
 
Download Autoruns on your Windows 10 VM

Extract and run the Autoruns file (Autoruns64) and select the Everything Tab

_Look through the entries._
_Click the Logon Tab. How many “Auto Entry” results do you see?_
I saw 19 “Auto Entry” results.
_Look through all of the entries that startup at Logon. Find three to do some research on. What information can you find out about those processes after performing an online search? (3 points)_
Microsoft Teams’ update.exe is a program that runs on Windows systems and its role is to update Microsoft programs every once in a while. It usually installs 2 files and is on average 504.12 MB (528,611,157 bytes) in size.
Java’s jusched.exe (sunjavaupdatesched) is a program that intends to run at start up to check if there are any available Java updates. If there are, then it will notify the user. It is part of the reason for Java’s infamous routine of constantly notifying users when there are updates available.
Adobe’s ccxprocess.exe has an unknown purpose, and so not much can be said about it. Considering how it is likely useless and that additional space is only a detriment to the computer, online experts recommend that most users remove the program.
_CITE the source(s) where you found the response to the question above._
https://www.shouldiremoveit.com/Microsoft-Teams-188911-program.aspx
https://www.bleepingcomputer.com/startups/jusched.exe-5259.html
https://www.file.net/process/ccxprocess.exe.html
_Right-click on a startup entry. What options are available to you? What do they mean?  In the screenshot below, I did a right-click on the entry “Java” the questions “What do they mean?” is asking what the options in the context menu mean (“Delete”, “Copy”, etc.)_
 There is Delete, Copy, Jump to Entry…, Jump to Image…, Verify Image, Check VirusTotal, Process Explorer…, Search Online…, Find…, and Properties…. They are to remove the startup entry, copy data from the startup entry, jump to the entry in the Registry Editor, jump to the program in Program Files, verify the validity of the program on an external site called VirusTotal, open the process in ProcessExplorer, search the process online, find a different process, and to check Autoruns’ properties. (Verify Image was not selectable and so was excluded from this list.)
_Export the results of autoruns into a CSV file. Upload the CSV file as a separate file along with your submission of this document (1 point)._
_Why is it important to save the data to a CSV file? (1 point)_
Since a CSV file is nothing but text, it is easier to import a CSV file to a spreadsheet or another storage database, regardless of the software being used, than it would be for other files.

**Disk Utilities**
 
Have you ever found that your hard drive is running out of space and you can’t figure out which directory is using the most data?  Du can come to your rescue, but you need to run it from the command prompt.
 
Preparation:

Download DU from the sysinternals website

Run a command prompt as administrator. Change directory (cd) to where the file has been downloaded. Paste the following line into the command prompt:
 
du –c “c:\Program Files\*”
 

_What information does this give you? How useful is this? Only handwritten submissions are required here. (1 point)_
'du' is not recognized as an internal or external command,
operable program or batch file.
_Add a 2 level search by adding “–L 2” to the command line as follows._
'du' is not recognized as an internal or external command,
operable program or batch file.
_Is this more useful? How would you use this tool to track down where your disk is filling up? (1 point)_
No, this is not useful, because I cannot get it to work despite following the instructions. However, I use the disk cleanup utility that is provided by Windows to track down where my disk is filling up instead.

