Placeholders are the secret sauce behind Mold's magic. They follow a simple pattern: `<% MOLD_TYPE_Variable %>`. Let's break down the different types and their superpowers:

| Type   | Syntax                                                      | Description                                                                                                                                                                                                                                                                            |
| ------ | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TEXT   | MOLD_TEXT_ProjName                                          | Accepts any string value. Perfect for project names, descriptions, or anything that needs a bit of text.                                                                                                                                                                               |
| CHOICE | MOLD_CHOICE_EnableGit                                       | Presents users with a list of options to choose from. Ideal for enabling/disabling features or making decisions.                                                                                                                                                                       |
| BLOCK  | MOLD_BLOCK_HelpContent_START and MOLD_BLOCK_HelpContent_END | BLOCK placeholders empower users to make content decisions. They present a simple yes/no question, determining if a specific text section makes it into the final output.  Important note: Every BLOCK placeholder must have clearly defined START and END points within the template. |

Sample file with Placeholders in it, lets call it `Function.ps1`

```powershell
function <% MOLD_TEXT_FunctionName %> {
    param ( )
    Write-Host "This is simple PowerShell Function"
}
```