# mano

the hand. the tool. drop it into your wordpress project and run wp, composer & co. inside docker.

mano is a single bash script that lives in your project root, like Laravel's `artisan`. It wraps `docker compose` and runs any other command inside your app container, in the same subfolder you are in on the host. You don't need PHP, Composer or WP-CLI on your machine.

```sh
./mano up
./mano wp plugin list
./mano composer require wp-plugin/akismet
./mano wp db export - > backup.sql
```

## Requirements

- Docker with Compose v2 (`docker compose`)
- bash: macOS, Linux, or Windows with WSL
- a `docker-compose.yml` (or `compose.yaml`) in your project root with an app service that has PHP, WP-CLI and Composer
- curl 7.76 or newer, for `./mano api`

## Install

Download mano into your project root, next to `docker-compose.yml`, and commit it with your project:

```sh
curl -fsSL https://raw.githubusercontent.com/manueo/mano/main/mano -o mano && chmod +x mano
```

To update mano, run the same command again. `./mano version` shows which version a project uses.

## Commands

| Command                  | What it does                                  |
|--------------------------|-----------------------------------------------|
| `./mano up [service…]`   | Start the containers                          |
| `./mano down`            | Stop and remove the containers                |
| `./mano restart`         | Restart the containers                        |
| `./mano build`           | Rebuild the images and start the containers   |
| `./mano logs [service…]` | Follow the logs                               |
| `./mano ps`              | Show the container status                     |
| `./mano sh`              | Open a shell in the app container             |
| `./mano test [name] [options]` | Run the PHPUnit tests of your plugins and themes, see [Tests](#tests) |
| `./mano api <user> <method> <route> [body]` | Call the WordPress REST API as a user, see [REST API](#rest-api) |
| `./mano help`            | List all commands, including project commands |
| `./mano version`         | Show the mano version                         |

Anything else is passed through to the app container:

```sh
./mano wp <command>          # WP-CLI
./mano composer <command>    # Composer
./mano php -v                # any other binary in the container
```

Commands run in the container's copy of your current folder. From `web/app/plugins/my-plugin` on the host, `../../../../mano composer install` runs in that plugin folder.

mano only allocates a TTY when it runs in a terminal, so pipes and redirects work and output stays byte-exact.

## Tests

```sh
./mano test                              # all plugins and themes with tests
./mano test my-plugin                    # only this plugin or theme
./mano test my-plugin --filter visitor   # options go to PHPUnit
./mano test --filter registered          # options for all of them
```

Every plugin and theme with a `phpunit.xml.dist` or `phpunit.xml` counts as tested. mano runs `vendor/bin/phpunit` in its folder inside the container and runs `composer install` there first if `vendor/` is missing. If one plugin fails, the others still run, and `./mano test` exits with code 1.

mano looks in `web/app/plugins`, `web/app/themes` (Bedrock), `wp-content/plugins` and `wp-content/themes`, whichever exist. Other folders go into `.mano/config` as `tests=`.

## REST API

```sh
./mano api <user> <method> <route> [body]
```

Calls the WordPress REST API as `<user>` (login, email or ID). You don't need a URL or a password: mano asks WordPress for the REST URL, creates a temporary application password for this one request and deletes it right after, also when the request fails or you press Ctrl+C.

```sh
./mano api admin GET wp/v2/posts
./mano api admin GET 'wp/v2/posts?status=draft&context=edit'
./mano api admin POST wp/v2/posts '{"title":"Hello","status":"draft"}'
./mano api admin POST wp/v2/posts @post.json            # body from a file
cat post.json | ./mano api admin POST wp/v2/posts @-    # body from stdin
./mano api admin DELETE 'wp/v2/posts/42?force=true'
```

- The route is relative to `/wp-json/`; a leading `/wp-json/` is ignored.
- In a terminal the JSON is pretty-printed. Piped, it stays compact, e.g. for `jq`.
- On HTTP errors (4xx, 5xx) mano prints WordPress' error JSON and exits with code 22.
- Application passwords need HTTPS. For local setups on plain http, set `WP_ENVIRONMENT_TYPE='local'` (with Bedrock in `.env`).

## Configuration

mano works without any configuration if your app service is called `app`, your project is mounted at `/var/www/html` and your plugins and themes live in the usual folders. Otherwise, add `.mano/config` to your project. Every key is optional:

```ini
# Name of the service in docker-compose.yml that runs PHP
service=app

# Where the project root is mounted inside that container
workdir=/var/www/html

# Folders whose plugins and themes ./mano test runs, separated by spaces
# (default: web/app/plugins, web/app/themes, wp-content/plugins, wp-content/themes)
tests=wordpress/wp-content/plugins wordpress/wp-content/themes
```

mano reads this file as `key=value` lines. It never executes it.

## Project commands

Every file in `.mano/commands/` becomes a command. The first line starting with `## ` is its description in `./mano help`.

`.mano/commands/test`:

```bash
#!/usr/bin/env bash
## Run the plugin tests
cd "$MANO_ROOT/web/app/plugins/my-plugin" && exec "$MANO" composer test "$@"
```

```sh
./mano test --filter ReleaseNoteTest
```

Project commands run on the host and get these environment variables:

| Variable       | Value                                     |
|----------------|-------------------------------------------|
| `MANO`         | path to the mano script, to call it again |
| `MANO_ROOT`    | project root on the host                  |
| `MANO_SERVICE` | app service name                          |
| `MANO_WORKDIR` | project root inside the container         |

A project command with the same name as a built-in command (`up`, `sh`, …) is ignored. A project command with the same name as a container binary (`wp`, `composer`, …) replaces it.

## Security

- **Keep mano outside your web root.** Your web server's document root must be a subfolder of the project, never the project root itself: `web/` with Bedrock, `public/` with Laravel. Otherwise mano and `.mano/` can be downloaded as plain files.
- `.mano/config` is only parsed. `.mano/commands/` are scripts that run on your machine: treat them like a Makefile and review them in projects you didn't write.

## License

MIT
