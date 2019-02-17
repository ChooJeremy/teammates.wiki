Git rebase notes: 

$ git rebase master
First, rewinding head to replay your work on top of it...
Applying: Update join to use response DTO
Applying: Fix lint
Applying: Update doc for get couse join status action.java
Applying: Consolidate join remind API on the serverside, update client side to point to single location

$ git rebase -i HEAD~<number of commits to backdate>