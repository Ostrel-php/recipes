# Ostrel Flex recipes

[Symfony Flex](https://symfony.com/doc/current/setup/flex.html) recipes of [Ostrel](https://github.com/Ostrel-php/ostrel), compiled in the format Flex reads from custom recipe repositories.

Ostrel is under MPL-2.0, which the contributed recipes repository does not accept, hence this repository ([ADR 0015](https://github.com/Ostrel-php/ostrel/blob/main/docs/adr/0015-feature-toggles-and-flex-recipe.md)).

## Usage

Declare the endpoint once in the `composer.json` of the application, before installing Ostrel:

```json
{
    "extra": {
        "symfony": {
            "endpoint": [
                "https://api.github.com/repos/Ostrel-php/recipes/contents/index.json",
                "flex://defaults"
            ]
        }
    }
}
```

The recipe registers the bundle, creates `config/packages/ostrel.yaml` and imports the routes declared on DTOs in `config/routes/ostrel.yaml`.

## Maintenance

Do not edit the files of this repository: the recipe sources live in the [`recipe/`](https://github.com/Ostrel-php/ostrel/tree/main/recipe) directory of Ostrel. Compile them with `make recipe` and copy the content of `var/recipes/` here.
