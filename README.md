# PowerShell-Commands

 Get-ChildItem -Recurse *.xml | sls "article-type"

 The native PowerShell equivalent to the Linux grep command is Select-String, which can also be called using its built-in short alias, sls.

 Because PowerShell passes structured objects rather than raw text, Select-String works beautifully for both scanning files and filtering command outputs.

 # Quick Syntax Guide
 ## Linux Grep Command                              PowerShell Equivalent (Select-String / sls)
 grep "pattern" file.txt                         Select-String -Path "file.txt" -Pattern "pattern"
 cat file.txt | grep "pattern"                   Get-Content file.txt | sls "pattern"
 grep -i "pattern" file.txt                      sls "pattern" file.txt (Case-insensitive by default)
 grep -r "pattern" *.txt                         Get-ChildItem -Recurse *.txt | sls "pattern"
 grep -v "pattern" file.txt                      sls "pattern" file.txt -NotMatch
 grep -A 2 -B 1 "pattern" file.txt               sls "pattern" file.txt -Context 1,2
