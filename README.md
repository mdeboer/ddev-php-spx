[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/mdeboer/ddev-php-spx/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/mdeboer/ddev-php-spx/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/mdeboer/ddev-php-spx)](https://github.com/mdeboer/ddev-php-spx/commits)
[![release](https://img.shields.io/github/v/release/mdeboer/ddev-php-spx)](https://github.com/mdeboer/ddev-php-spx/releases/latest)

# DDEV Php Spx

## Overview

This add-on integrates Php Spx into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get mdeboer/ddev-php-spx
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev describe` | View service status and used ports for Php Spx |
| `ddev logs -s php-spx` | Check Php Spx logs |

## Advanced Customization

To change the Docker image:

```bash
ddev dotenv set .ddev/.env.php-spx --php-spx-docker-image="ddev/ddev-utilities:latest"
ddev add-on get mdeboer/ddev-php-spx
ddev restart
```

Make sure to commit the `.ddev/.env.php-spx` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `PHP_SPX_DOCKER_IMAGE` | `--php-spx-docker-image` | `ddev/ddev-utilities:latest` |

## Credits

**Contributed and maintained by [@mdeboer](https://github.com/mdeboer)**
