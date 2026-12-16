# github-action-renovate-config-validator

GitHub Actions and reusable workflow for renovate-config-validator

[action.yaml](action.yaml), [Reusable workflow](.github/workflows/renovate-config-validator.yaml)

This action runs [@suzuki-shunsuke/renovate-config-validator](https://github.com/suzuki-shunsuke/renovate-config-validator), renovate-config-validator bundled into a single file.
It's installed in a few seconds, while installing renovate takes tens of seconds.
The version of @suzuki-shunsuke/renovate-config-validator is the same as the version of renovate.

## :rocket: Recent Update

- v3.0.0: :warning: Configuration files are validated as repository configuration by default. Global self-hosted configuration files are validated with the new input `global_config_file_path`. See [Migration from v2](#migration-from-v2)
- v2.5.0: Support the input `global` to validate configuration files as repository configuration (`--no-global`)
- v2.4.0: Support the reusable workflow
- v2.3.0: :zap: Much faster. Validation finishes in a few seconds instead of tens of seconds (19s → 6s in our CI) [#1224](https://github.com/suzuki-shunsuke/github-action-renovate-config-validator/pull/1224)
- v2.2.0: JSONC configuration files such as renovate.jsonc are validated by default
- v2.1.0: Cache ~/.npm by default, which improves the performance and mitigates API rate limit issues
- v2.0.0: Node.js 24 is installed by default to support the latest Renovate

## Input

Please see [action.yaml](action.yaml) too.

## `node-version`

required: false

The input was introduced from v2.0.0.
As of v2.0.0, this action installs Node.js using actions/setup-node by default.
If `node-version` is `none`, the installation is skipped.
We started installing Node.js by default because the Node.js version which is pre-installed into GitHub Actions `ubuntu-latest` runner is old (v20) and doesn't support the latest Renovate.

### `strict`

required: false

The input was introduced from v1.0.0.
Either `true` of `false`.
If it's `true`, renovate-config-validator's --strict option is set.
The default is `true`.

### `validator_version`

required: false

The version of renovate-config-validator.
By default, the latest version is used.
If @suzuki-shunsuke/renovate-config-validator of the version isn't published, renovate is installed instead.

### `config_file_path`

required: false

Renovate repository configuration file paths.
They are validated as repository configuration, which means renovate-config-validator's `--no-global` option is set.
Presets such as `default.json` are also repository configuration.
By default, the following files are validated.

* .github/renovate.json
* .github/renovate.jsonc
* .github/renovate.json5
* .gitlab/renovate.json
* .gitlab/renovate.jsonc
* .gitlab/renovate.json5
* .renovaterc.json
* .renovaterc.jsonc
* .renovaterc.json5
* renovate.json
* renovate.jsonc
* renovate.json5
* .renovaterc

If you want to validate multiple files, you can pass multiple lines.
Leading spaces on each line are removed.

```yaml
with:
  config_file_path: |
    default.json
    foo.json
```

You can pass `config_file_path` through output command.

```yaml
      - id: files
        run: |
          set -euo pipefail
          files=$(git ls-files | grep renovate.json)
          # https://stackoverflow.com/a/74232400
          EOF=$(dd if=/dev/urandom bs=15 count=1 status=none | base64)
          {
            echo "files<<$EOF"
            echo "$files"
            echo "$EOF"
          } >> "$GITHUB_OUTPUT"
      - name: Pass files through output
        uses: suzuki-shunsuke/github-action-renovate-config-validator@v1.1.0
        with:
          config_file_path: ${{ steps.files.outputs.files }}
```

If the configuration has `env`, the environment variable names must be allowed by `allowedEnv` of the global configuration.
Similarly, `headers` of `hostRules` must be allowed by `allowedHeaders`.
You can set them via the environment variables `RENOVATE_ALLOWED_ENV` and `RENOVATE_ALLOWED_HEADERS`.

```yaml
- uses: suzuki-shunsuke/github-action-renovate-config-validator@v3
  with:
    config_file_path: default.json
  env:
    RENOVATE_ALLOWED_ENV: '["GO*"]'
```

Validating repository configuration requires Renovate v42.88.0 or later, which added `--no-global`.

### `global_config_file_path`

required: false

The input was introduced from v3.0.0.
Renovate global self-hosted configuration file paths such as `config.js`.
They are validated as global configuration.
You can pass multiple files by multiple lines.

This input doesn't change how `config_file_path` is handled.
If `config_file_path` isn't set, files in the default locations are still validated as repository configuration.
So you can validate both global configuration and repository configuration at once.

```yaml
- uses: suzuki-shunsuke/github-action-renovate-config-validator@v3
  with:
    global_config_file_path: config.js
```

Both validations run even if one of them fails, and the action fails if either of them fails.

### `npm_cache`

required: false

Enable npm cache.
If it's "true", the npm cache is enabled.
By default, the npm cache is disabled.

The npm cache was enabled by default to speed up the installation of renovate and reduce 403 errors from the npm registry ([#1091](https://github.com/suzuki-shunsuke/github-action-renovate-config-validator/issues/1091)).
But the bundled renovate-config-validator is small enough and depends on few packages, so the npm cache is usually unnecessary.
It may be useful when renovate is installed because @suzuki-shunsuke/renovate-config-validator of `validator_version` isn't published.

## Output

Nothing.

## Example

```yaml
name: renovate-config-validator

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: suzuki-shunsuke/github-action-renovate-config-validator@v1.0.1
```

You can specify renovate-config-validator version and configuration file path.

```yaml
steps:
  - uses: suzuki-shunsuke/github-action-renovate-config-validator@v1.0.1
    with:
      validator_version: "31.15.0"
      config_file_path: renovate.json5
      strict: "false"
```

## Migration from v2

As of v3, configuration files are validated as repository configuration by default.
Configuration files in the default locations such as `renovate.json` and files passed by `config_file_path` were validated as global self-hosted configuration in v2.
The following configuration was valid in v2 but is invalid in v3.

- Global only options such as `onboarding` and `allowedEnv`
- Presets starting with `global:` in `extends`
- `allowInternal` in `hostRules`
- `env` and `headers` of `hostRules` that aren't allowed by the global configuration such as `RENOVATE_ALLOWED_ENV` and `RENOVATE_ALLOWED_HEADERS`

How to migrate:

- If you pass global self-hosted configuration files such as `config.js` by `config_file_path`, pass them by `global_config_file_path` instead.

    ```yaml
    # v2
    - uses: suzuki-shunsuke/github-action-renovate-config-validator@v2
      with:
        config_file_path: config.js
    # v3
    - uses: suzuki-shunsuke/github-action-renovate-config-validator@v3
      with:
        global_config_file_path: config.js
    ```

- If you set `validator_version` older than v42.88.0, update it to v42.88.0 or later. `--no-global` was added in v42.88.0.
- If you set the input `global`, remove it. `global: "false"` is the same as the default behaviour of v3. Pass files validated with `global: "true"` by `global_config_file_path`.
- If your repository configuration has `env` or `headers` of `hostRules`, allow them by the environment variables `RENOVATE_ALLOWED_ENV` and `RENOVATE_ALLOWED_HEADERS`.

    ```yaml
    - uses: suzuki-shunsuke/github-action-renovate-config-validator@v3
      env:
        RENOVATE_ALLOWED_ENV: '["GO*"]'
    ```

- If the validation still fails, remove configuration that is invalid in repository configuration (global only options, `global:` presets, and `allowInternal`). They don't work in repository configuration or cause errors when Renovate runs.

## License

[MIT](LICENSE)
