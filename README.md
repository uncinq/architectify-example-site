# architectify-example-site

Some content for your Hugolify website

## Install

This site runs on Hugolify v2. Its configuration lives in `config/_default/`:

- `module.yaml`: Hugo modules (theme, icons, styling)
- `languages.yaml`: site languages and titles

Icons are [Lucide](https://lucide.dev/icons/) by default (`phone`, `mail`, `map-pin`…), and brands use Simple Icons (`brand:github`).

To reuse this site as a module, import it in `config/_default/module.yaml`:

```yml
imports:
  - path: github.com/uncinq/architectify-example-site/v2
```

## Documentation

https://github.com/hugolify/hugolify-template/wiki

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
