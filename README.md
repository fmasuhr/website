# Website

Personal website of Fionn Masuhr

## Getting Started

### Dependencies

The Ruby and Node.js versions are pinned in `.ruby-version` and
`.node-version`. With [mise](https://mise.jdx.dev), install them with

```sh
mise install
```

Install dependencies via [Bundler](https://bundler.io)

```sh
bundle install
```

### Development

To build the pages you can use Jekyll via command line:

```sh
bundle exec jekyll build
```

During development it might be usefull to run a webserver which is
automatically building the newest site. This can be also done via Jekyll

```sh
bundle exec jekyll serve
```
