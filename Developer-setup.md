In order to save time and have a uniform way of coding a project, it is a best practice for developers to share a common dev setup. This makes it easy for developers to get started having the right tools and processes already in place. 

> The right way is the easy way

# Task 1: Editors and configuration

- The Editor of choice is Visual Studio Code.
- Create a `.editorconfig` file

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

- install the [editorconfig plugin](https://editorconfig.org/) for VS code

# Task 2: Dependencies

Use npm package manager. The package.json provided in the example project contains the packages needed for the app and for the development process. Add link...

[2nd factor](https://12factor.net/dependencies) of the twelve factor app. Explicitly determine dependency versions. So this is why we use ^5.0.0 for example.

Using `npm upgrade` the npm will upgrade the packages to the latest patch version.

If you want to find and upgrade packages to their most recent major or minor version use the ncu

# Task 3: Web Server

We are using express as both our development and production server.

Also we are using browserSync for seeing how it looks on different screens.

For sharing work in progress with other members of the team one can use:
- localtunnel (for accessing the machine behind a firewall)
- ngrok (for accessing the machine behind a firewall but with password capabilities for security)
- now (for node apps)
- surge (for static web files)

# Task 4: Automation

for automation we are just going to use npm scripts.

# Task 5: Transpiling

For transpiling we will use Babel in order to get the latest and greatest features of JS to run in platforms that don't yet support them.

# Task 6: Bunlding

For bunlding we are going to use webpack to include both js, css and images

# Task 7: Linting

For linting we are going to use eslint with a present set of rules. Set up also watch

Linting enforces consistency across team and avoids mistakes.