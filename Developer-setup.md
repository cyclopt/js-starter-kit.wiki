In order to save time and have a uniform way of coding a project, it is a best practice for developers to share a common dev setup. This makes it easy for developers to get started having the right tools and processes already in place. 

> The right way is the easy way

# Task 1: Editors and configuration

The editor of choice (and a very popular choice among developers) is Visual Studio Code. To share the same IDE configuration among developers in a project, a good practice is to create an `.editorconfig` file.

According to [editorconfig website](https://editorconfig.org/):

> EditorConfig helps developers define and maintain consistent coding styles between different editors and IDEs.

```
# editorconfig.org
root = true    
[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true     
[*.md]
trim_trailing_whitespace = false
```

To start working with editor config files in VS code you can install the [editorconfig plugin](https://editorconfig.org/).

# Task 2: Dependencies

For managing dependencies you can use the npm package manager. The [package.json](https://github.com/cyclopt/js-starter-kit/blob/master/package.json) provided in the example project contains the packages needed for the app and for the development process.

For dependencies, the [2nd factor](https://12factor.net/dependencies) of the twelve factor app states that one should explicitly determine dependency versions. So this is why we use ^5.0.0 for example. This means that we accept minor releases (which keep backwards compatibility), but not major which may break our app. For more information on semantic versioning please see [here](https://docs.npmjs.com/getting-started/semantic-versioning).

Using `npm update` the npm command will upgrade the packages to the latest minor version (see [here](https://docs.npmjs.com/cli/update)). If you want to find and upgrade packages to their most recent major or minor version use the `ncu`. It's a good practice to periodically update the packages your application depends on. 

# Task 3: Web Server

We are using express as both our development and production web server.

One may also use browserSync for seeing how it looks on different screens.

For sharing work in progress with other members of the team one can use:
- `localtunnel` (for accessing the machine behind a firewall)
- `ngrok` (for accessing the machine behind a firewall but with password capabilities for security)
- `now` (for node apps)
- `surge` (for static web files)

# Task 4: Automation

For task automation we are just going to use [npm scripts](https://github.com/cyclopt/js-starter-kit/blob/master/package.json#L5).

# Task 5: Transpiling

For transpiling we will use Babel in order to get the latest and greatest features of JS to run in platforms that don't yet support them.

# Task 6: Bunlding

For bundling we are going to use the webpack capabilities provided out of the box by the create-react-app package.

# Task 7: Linting

Linting (the process of analyzing source code to flag programming errors, bugs, stylistic errors, and suspicious constructs) enforces consistency across team and avoids mistakes.

For linting we are going to use [eslint](https://eslint.org/) with a preset set of rules. Set up also watching or eslint plugin in VS code for linting while coding.

