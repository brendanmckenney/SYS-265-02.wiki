This lab covered a variety of topics, including: Creating an OU via powershell, Deleting an OU via powershell, moving items to a new OU, searching the event log using powershell.

## Creating an OU via powershell
This is the most simple of the things covered in the lab. It requires one command, which is shown below:
`New-ADOrganizationalUnit -Name "NAMEOFOU"`

## Deleting an OU via powershell
This part of the lab was also simple, and only required one command. However, if the OU that you are trying to delete was created with the option "Protect this OU from accidental deletion" the powershell code requires a few more lines.

### HOW TO DELETE IF NOT PROTECTED: 
`Remove-ADOrganizationalUnit -Identity "OU=TestOU,DC=Brendan,DC=com"`

### HOW TO DELETE A PROTECTED OU:
`Get-ADOrganizationalUnit -filter "Name -eq 'Test OU'" | Set-ADOrganizationalUnit 
ProtectedFromAccidentalDeletion $False -PassThru | Remove-ADOrganizationalUnit`

## Moving items to a new OU via powershell or GUI
In my lab, I chose to move the items via the Active Directory Users and Computers GUI. This is much simpler and only involves dragging and dropping the desired users or computers into the desires OU.

## Searching the event log via powershell
In this instance, I was searching for instances of the word "PuTTY" in the System event log. This is the powershell command I used.
`Get-EventLog -LogName System -Message *PuTTY*`