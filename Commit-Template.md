The commit template is specified at `.gitmessage` file.

You can configure this file as default template typing the next command:

`git config --global commit.template ./.gitmessage`

The template follows this guidelines:

```
[#<issue id>] <commit title> (limited to 50 chars this line)

<commit description> (not mandatory)

<commit co-authors> (if exists)
```
