[Home page](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki)

Open admin powershell and enter:

`Rename-Computer -NewName "wks01-final"`

This renames the computer to "wks01-final"

`Add-Computer -DomainName "final.local" -Credential "final-adm" -Restart`

This joins the computer to the sys265.local domain, and uses the final-adm account to authorize.