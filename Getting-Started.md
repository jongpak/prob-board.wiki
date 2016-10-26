# Prob-board
*A simple web board based on [prob-framework](https://github.com/jongpak/prob-framework)*

## Installation
### Configuration
```
> cp .htaccess.example .htaccess
> cp config/site.php.example config/site.php
> cp config/db.php config/db.php
> cp app/Auth/config/accounts.php.example app/Auth/config/accounts.php
```

### Making directories
```
> mkdir data/attachment
```

### Dependency package update
```
> ./composer.phar update
```

### Creating table schema
```
./vendor/doctrine/orm/bin/doctrine orm:schema-tool:update
```