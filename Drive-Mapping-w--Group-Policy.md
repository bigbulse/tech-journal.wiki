### Open Server Manager in the Domain Admin Wks
1. Select `tools` in the top right
2. Click `Group Policy Management`
3. Select your domian
4. Create a GPO in this domain
5. Name it
6. Right click it, select `edit`
7. Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
8. Right click, click `New` then `Mapped Drive`

## Mapping Properties
### General
* Action: Update
* Location: the location of the drive you're mapping to
* Label as: Name the drive will show up 
* Drive Letter: Select the drive letter of your choice

### Common
* Check `Run in logged on users’s security context`
* Check `Item-level targeting`

**Targeting**
1. Select `New Item`
2. Select `OU` then select the OU you wish to target
3. Click `OK` and `Apply`

## Enforcing the policy
1. Right click the policy, click `Enforce`
2. Run the command `gpupdate /force`
3. Boot wks as a user in the specified OU
4. The mapped drive should be under `This PC`, if not reboot the server
