# Default

The default action will start the pug service. Simply run the `pudl` command without any additional arguments to trigger this action.

# Init

Initialize a new `pudl` project. This action will copy the initial project files and replace placeholders with actual values. This action triggers a series of questions that are prompted on the command line. The following values are requested:

- project name
- author name
- author email

#### Usage

```
pudl new my-project
pudl new .
pudl init
pudl init .
pudl init my-project
```