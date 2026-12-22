# AGENTS.md

Guidance for coding agents and contributors working on `{auth0}`, an R package on CRAN that adds Auth0 login to Shiny apps. The plan is to also cover the Auth0 Management API. See the "Roadmap" section of `README.Rmd`.

## Commands

Run from the package root:

```r
devtools::load_all()      # load the package for interactive work
devtools::document()      # regenerate man/ and NAMESPACE
devtools::test()          # run tests, once tests/ exists
devtools::check()         # must finish with 0 errors, 0 warnings, 0 notes
devtools::build_readme()  # regenerate README.md from README.Rmd
pkgdown::check_pkgdown()  # validate the site configuration
```

Never edit generated files by hand: `man/*.Rd`, `NAMESPACE` and `README.md`. Edit the roxygen comments or `README.Rmd` and regenerate.

## Layout

| Path | Contents |
|---|---|
| `R/auth0.R` | Reading `_auth0.yml`, building the connection info, exchanging the code for a token |
| `R/shiny.R` | `auth0_ui()`, `auth0_server()`, `shinyAppAuth0()` |
| `R/logout.R` | Logout button, URL and action |
| `R/utils.R` | Package options, config file lookup, URL cleanup |
| `inst/*/` | Example apps, shown on the site through `vignettes/examples/` |
| `revdep/` | Reverse dependency checks |

How a login works:

1. `auth0_ui()` receives the request. Without a valid `code` and `state`, it redirects the browser to `/authorize`.
2. Auth0 sends the browser back with `code` and `state`.
3. `auth0_server()` exchanges the code at `/oauth/token`, calls `/userinfo`, and stores the results in `session$userData$auth0_credentials` and `session$userData$auth0_info`.

## Backward compatibility

The package has users in production. Do not introduce breaking changes. The public contract is:

- exported functions, their argument names, order and defaults;
- the `_auth0.yml` format, including the legacy `shiny_config$remote_url`;
- the options `auth0_config_file`, `auth0_disable` and `auth0_local`;
- the environment variables `AUTH0_USER`, `AUTH0_KEY` and `AUTH0_SECRET`;
- `session$userData$auth0_info` and `session$userData$auth0_credentials`, which are plain lists with the field names Auth0 returns;
- the element names in the list returned by `auth0_info()`.

Add new arguments after the existing ones, with defaults that keep the current behavior. When something has to go, deprecate it with a warning for at least one minor release before removing it.

## R conventions

- Follow the [tidyverse style guide](https://style.tidyverse.org/): `snake_case`, `<-`, two spaces, lines up to 80 characters. Do not reformat code unrelated to your change.
- Call other packages as `pkg::fun()`. Never use `library()` or `require()` inside `R/`.
- Do not change global state: no `<<-` to the global environment, and restore any option or environment variable you set. The current `redirect_uri <<-` is a known bug, not a pattern to copy.
- Keep `Imports` small, and justify each new dependency. Use `Suggests` plus `rlang::check_installed()` or `requireNamespace()` for optional features.
- Validate user input early. Error messages say what is wrong and how to fix it.
- Document every exported function with roxygen2 in Markdown, including `@param`, `@return` and `@examples`. Examples must not need credentials or a network: wrap them in `if (interactive())`.
- User-visible changes need a bullet in `NEWS.md`, under the development version, with the issue number.
- Write code, documentation, commits and issues in English. Do not use em dashes or en dashes in text.

## HTTP and the move to httr2

The package still uses `{httr}`, which is superseded. The plan is to migrate to `{httr2}` without changing the public contract above.

- Write new HTTP code with `{httr2}`. Do not add new uses of `{httr}`.
- Moving to `{httr2}` raises the minimum R version to 4.1. Declare it in `DESCRIPTION`.
- `httr2::req_oauth_auth_code()` is for interactive use and does not fit a Shiny callback. In the login flow, build the authorization URL and exchange the code explicitly.
- Before replacing an `{httr}` call, write a test that fixes its current behavior.

## Management API functions

- One internal request function handles authentication, user agent, retries, pagination and errors. Every wrapper goes through it.
- Name wrappers `auth0_<resource>_<verb>()`, for example `auth0_users_list()`. The verbs are `list`, `get`, `create`, `update` and `delete`.
- The source of truth is the [official OpenAPI description](https://auth0.com/docs/api/management/openapi.json). Check paths, scopes and parameters there instead of relying on memory.
- Respect the rate limits. On 429, wait until the time given in `x-ratelimit-reset`.
- `GET /users` returns at most 1,000 users per search. Use an export job for more, and never truncate silently.
- Functions that delete or overwrite tenant data require explicit identifiers and have no "delete all" default.
- State in the documentation which scopes each function needs.

## Security

- Never print, log, commit or include in an error message a client secret, token, authorization code or `.Renviron` content. Print methods must redact them.
- Generate `state` and PKCE verifiers with a cryptographic source, never `sample()`. Use one value per login attempt and bind it to the browser that started it.
- Treat everything in the query string as untrusted. Encode it before using it in a URL, HTML or JavaScript.
- Management API credentials are for setup and administration. A public Shiny app should not carry them unless it needs them.
- Report vulnerabilities privately to the maintainer, not in a public issue.

## Tests

There is no test suite yet. Creating one is the first roadmap step.

- Use `{testthat}` 3rd edition, with `tests/testthat/test-<file>.R` matching `R/<file>.R`.
- A bug fix starts with a test that fails without the fix.
- Tests never reach the network or a real tenant. Mock responses with `httr2::local_mocked_responses()` and use made-up credentials.
- Use `{withr}` for temporary options, environment variables and files.
- Test the UI function with fake request objects and the server function with `shiny::testServer()`.
- Cover local and deployed URLs, `app.R` and `ui.R`/`server.R` apps, and more than one simultaneous session.

## Before opening a pull request

1. `devtools::document()` leaves no uncommitted changes.
2. `devtools::check()` is clean.
3. `NEWS.md` is updated and, when relevant, `README.Rmd` was edited and rendered.
4. The pull request covers one subject and references its issue.

CRAN submission, version bumps, tags and releases are done by the maintainer. Do not do them unless asked.

## Issue labels

| Label | Meaning |
|---|---|
| `bug` | Confirmed defect that needs a fix |
| `documentation` | The behavior is right, but the documentation must improve |
| `roadmap` | Planned work |
| `fixed` | Already solved in a released version and can be closed |
| `out-of-scope` | Not planned for this package |
