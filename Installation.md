# Local installation using Composer
WsdlToClass is installed as a application dependency using composer:
```bash
composer require --dev 'dvandersluijs/wsdl-to-class:^0.3'
```

Or simply add a dependency on dvandersluijs/wsdl-to-class to your project's composer.json file.
```json
{
    "require": {
        "dvandersluijs/wsdl-to-class": "^0.3"
    }
}
```

# System wide installation using composer
For a system-wide installation of WsdlToClassvia Composer, you can run:
```bash
composer global require "dvandersluijs/wsdl-to-class:^0.3"
```
Make sure you have ~/.composer/vendor/bin/ in your path.