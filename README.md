# Yuxiao Wang · [lehue.cn](https://lehue.cn/)

Personal academic website built with Jekyll and published by GitHub Pages.

| Page | Source |
| --- | --- |
| [Research](https://lehue.cn/) | `_pages/about.md` |
| [Publications](https://lehue.cn/publications/) | `_pages/publications.html` and `_publications/` |
| [CV](https://lehue.cn/cv/) | `_pages/cv.md` |

Edit profile details in `_config.yml` and navigation in `_data/navigation.yml`. The three pages share `_layouts/profile.html` and `assets/css/profile.css`.

Each publication record with `selected: true` appears in ascending `order`. Provide a DOI link in `paperurl`. The CV maintains a separate full list grouped by authorship. Former individual paper URLs are kept as redirects in the page headers.

## Local preview

With Ruby and Bundler installed, run `bundle install` and `bundle exec jekyll serve`. Open [localhost:4000](http://localhost:4000/).

The site is adapted from [Academic Pages](https://github.com/academicpages/academicpages.github.io). See [LICENSE](LICENSE) and the [Inter font license](assets/fonts/inter/OFL.txt).
