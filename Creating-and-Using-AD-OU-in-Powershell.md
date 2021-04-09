**Note**

    CN = Common Name
    OU = Organizational Unit
    DC = Domain Component


## Creating a new Organizational Unit via Powershell
`New-ADOrganizationalUnit -Name "NamesGoesHere"`

## Listing AD Users
`Get-ADuser`
(set filter to * when prompted)

## Moving Users and Computers to OU via powershell
`Move-ADObject -Identity "CN=UserNameGoesHere, CN=User, DC=DomainName, DC=local" -TargetPath "OU=OUname, DC=DomainName, DC=local"`

## Deleting an OU via Powershell
`Set-ADOrganizationalUnit "OU=OUname, DC=DomainName, DC=local" -ProtectedFromAccidentalDeletion $false`

`Remove-ADOrganizationalUnit "OU=OUname, DC=DomainName, DC=local" -Recursive`
