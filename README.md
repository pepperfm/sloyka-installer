# Sloyka installer

Experimental Sloyka CLI, PHP ^8.6 (ext-mbstring, ext-pcntl, ext-posix), Composer. Vue also requires Bun and ext-pdo_pgsql. PostgreSQL server is not required for the initial Welcome page.

    composer global require pepperfm/sloyka-installer:^0.2
    sloyka new
    sloyka new my-app --preset vue --yes --no-interaction
    cd my-app
    php bake dev

For HTTP use --preset http and php bake serve. Framework PHP APIs use the Sloyka namespace from 0.2; application code retains App. New starters keep server, type generation and migration runners inside the Console package, with no application router.php or bin directory. Existing applications are not automatically migrated.

[New project](https://github.com/pepperfm/sloyka/blob/master/docs/new-project.md) · [Architecture](https://github.com/pepperfm/sloyka/blob/master/docs/application-architecture.md) · [Developer guide](https://github.com/pepperfm/sloyka/blob/master/docs/developer-guide.md).

Source snapshot: b4c9f4b9c0476c2bf65d14b435b8a3443692e069
