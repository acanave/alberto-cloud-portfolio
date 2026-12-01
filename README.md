# Alberto D Canaveral · Portfolio

Source for my systems engineering and cloud portfolio. The site brings together project case studies, technical skills, and a printable résumé.

[Live portfolio](https://albertocanaveral.com/) · [Project case studies](https://albertocanaveral.com/projects/) · [Printable résumé](https://albertocanaveral.com/resume/)

## Stack

The site is built with [Hugo](https://gohugo.io/), uses custom templates and CSS over the vendored [Hugo Profile theme](https://github.com/gurusabarish/hugo-profile), and is hosted on AWS Amplify.

- [`content/projects/`](content/projects/) holds the case studies.
- [`layouts/`](layouts/) and [`assets/css/`](assets/css/) contain the page templates and styles.
- [`hugo.toml`](hugo.toml) configures the site.

## Run locally

Use Hugo 0.150.0 to match the production build.

```sh
hugo server --bind 127.0.0.1
```

Open the URL printed by Hugo to preview the site. The following command generates the static files in `public/`.

```sh
hugo --minify
```

## Deployment

AWS Amplify builds from `main` and publishes the generated static site at [albertocanaveral.com](https://albertocanaveral.com/).

## License

The repository is licensed under [MIT](LICENSE). The vendored Hugo Profile theme is also [MIT licensed](themes/hugo-profile/LICENSE).
