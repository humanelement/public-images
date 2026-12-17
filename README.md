# public-images

Public Docker images used to build Magento applications for artifact-based deployments.

Instead of building a Magento application on the servers it runs on, a project's GitHub Actions workflow runs inside one of these images to do the build. It runs the database-less build steps (Composer install, DI compilation, static content generation), packs the result into an archive and publishes it. The deployment then downloads that archive and puts it in place. This keeps build tools and build load off production hosts and means every environment gets the same build output.

## Images

All images are published to the GitHub Container Registry under `ghcr.io/humanelement/magento-php`.

| Tag      | Base image    | Composer | Directory             |
|----------|---------------|----------|-----------------------|
| `7.4-cli` | `php:7.4-cli` | 1.10.26  | `magento-php-74-cli/` |
| `8.1-cli` | `php:8.1-cli` | 2.5.8    | `magento-php-81-cli/` |
| `8.2-cli` | `php:8.2-cli` | 2.6.6    | `magento-php-82-cli/` |
| `8.3-cli` | `php:8.3-cli` | 2.6.6    | `magento-php-83-cli/` |
| `8.4-cli` | `php:8.4-cli` | 2.6.6    | `magento-php-84-cli/` |
| `8.5-cli` | `php:8.5-cli` | 2.9.8    | `magento-php-85-cli/` |

Images are built for `linux/amd64` only.

### What's included

Every image includes:

- **PHP extensions Magento needs:** `bcmath`, `bz2`, `calendar`, `exif`, `gd` (with FreeType, JPEG and WebP), `gettext`, `intl`, `mbstring`, `mysqli`, `opcache`, `pcntl`, `pdo_mysql`, `soap`, `sockets`, `sodium`, `sysvmsg`, `sysvsem`, `sysvshm`, `xsl`, `zip`, plus `imagick`, `redis` and `ssh2` from PECL. The 8.x images also include `ftp`. OPcache is built into PHP itself from 8.5 on, so the `8.5-cli` image has it without installing it separately.
- **Composer**, at the version listed above.
- **Node.js 18**, from NodeSource, for frontend tooling such as Grunt, Hyvä/Tailwind builds and other npm-based asset pipelines.
- **CLI utilities:** `git`, `rsync`, `zip`/`gzip`, `default-mysql-client`, `vim`, `lsof`, `procps`, `cron`, `msmtp`, `mailutils`.

> **PHP 7.4 note:** the `7.4-cli` image is frozen. It's still published for legacy projects, but it isn't rebuilt automatically anymore. PHP 7.4 and its Debian bullseye base have both reached end of life, so a rebuild would pick up no security fixes. The Dockerfile is kept, and points apt at `archive.debian.org`, so the image can be rebuilt by hand if needed (see [Building locally](#building-locally)).

## Using the images

Use an image as the job container in a project's build workflow. Here's a minimal sketch:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/humanelement/magento-php:8.3-cli
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: composer install --no-dev --prefer-dist --optimize-autoloader

      - name: Compile DI
        run: bin/magento setup:di:compile

      - name: Deploy static content
        run: bin/magento setup:static-content:deploy -f en_US

      - name: Package artifact
        run: tar -czf build.tar.gz --exclude=.git .

      - uses: actions/upload-artifact@v4
        with:
          name: magento-build
          path: build.tar.gz
```

Magento can only compile and deploy static content without a database if `app/etc/config.php` already contains the scopes and themes configuration. Run `bin/magento app:config:dump scopes themes` and commit the result to the project repository.

Use the image tag that matches the PHP version the project runs in production.

## Building and publishing

Each image except `7.4-cli` has its own workflow in `.github/workflows/`. A workflow builds its image and pushes it to GHCR when any of these happen:

- **Weekly schedule:** every Sunday at 00:00 UTC, so the images pick up upstream base image, security and PECL updates.
- **Push to the image's directory:** for example, changes under `magento-php-83-cli/`.
- **Manual run:** start a workflow by hand, from the Actions tab (**Run workflow**) or with the GitHub CLI, for example `gh workflow run "Build PHP 8.3 CLI Image"`. Use this to publish a base image's security release before the next weekly build. Each run rebuilds without a layer cache, so it picks up the newest `php:X.Y-cli` base.
- **Force-build tags:** pushing the tag `force-build` rebuilds every image, and `force-build-<version>` (for example `force-build-8.3`) rebuilds one image. A tag that already exists has to be deleted and pushed again before it triggers another build, so a manual run is usually easier.

To publish a manual rebuild of the frozen 7.4 image, build it locally and push it to `ghcr.io/humanelement/magento-php:7.4-cli` with a token that has `write:packages` permission.

GitHub disables scheduled workflows after 60 days with no repository activity. If the weekly builds stop, make a trivial commit (for example, bump the counter comment in `.gitignore`) to start them again.

### Building locally

```sh
docker build --platform linux/amd64 -t magento-php:8.3-cli magento-php-83-cli
```

## Adding a new PHP version

1. Copy the newest `magento-php-XX-cli/` directory and update the `FROM` line, the Composer version and any PECL or extension changes.
2. Copy the matching workflow in `.github/workflows/` and update the name, path filter, `force-build-X.Y` tag, build context and image tag.
3. Add the new image to the table in this README.
