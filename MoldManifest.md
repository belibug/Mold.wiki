The MoldManifest is a JSON file that holds the template data. It holds all the information Mold needs to bring your template to life. There are two main parts to this file:

> [!Warning]
>
> Use the `New-MoldManifest` command to generate a template manifest file. This ensures your schema is valid and saves you from potential headaches down the road. 😉

- **Metadata:**  This section is like the template's ID card. It contains essential information like:
  - Name: A unique identifier for your template.
  - Title: A user-friendly name for the template.
  - Description: A brief overview of what the template does.
- **Parameters:** This is where the real action happens. It's a list of all the placeholders in your template, along with some additional details about each one, such as:
  - **Caption:** A clear and concise label for the input field.
  - **Message:** A more detailed message or instruction for the user.
  - **Prompt:** Short prompt message before input field.
  - **Type:** The specific type of placeholder (TEXT, CHOICE, or BLOCK).
  - **Choices:** (For CHOICE types) A list of options the user can select from.
  - **Default:** A pre-filled value that gets used if the user doesn't provide any input.

>  [!Tip]
>
> The **Default** field in your Parameters section is your template's safety net. It holds the value that gets assigned if the user skips a question. But, if you want to make a question mandatory, simply set **Default** to the special keyword `MANDATORY`. This forces the user to provide an answer before moving on.

Sample Mold Manifest for above template

```json
{
  "metadata": {
    "name": "SimpleFunction",
    "version": "0.0.1",
    "title": "Simple PowerShell function",
    "description": "Creates a PowerShell function from template"
  },
  "parameters": {
    "FunctionName": {
      "Caption": "Function Name",
      "Message": "Provide a valid name for function, using Verb-Noun syntax recomended",
      "Prompt": "Name",
      "Type": "TEXT",
      "Default": ""
    }
  }
}
```
