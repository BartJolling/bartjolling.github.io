# bartjolling.github.io

This the repository for my [personal website](https://bartjolling.github.io/) built with [Github Pages](https://pages.github.com/) and [Jekyll](https://jekyllrb.com/)

I have described my setup using Windows Subsystem for Linux (WSL2)
- for Ubuntu 18.04 with Ruby 2.5 [in this post](https://bartjolling.github.io/blog/2018/11/18/jekyll-on-wsl-for-github-pages.html)
- for Ubuntu 22.04 with Ruby 3.0 [in this post](https://bartjolling.github.io/blog/2023/10/21/jekyll-on-wsl-ubuntu-22-04.html)

# development

Tested on Ubuntu 26.04 in WSL2 in Windows 11

``` bash
sudo apt-get update
sudo apt-get install -y git ruby-full ruby-bundler build-essential zlib1g-dev
git clone https://github.com/BartJolling/bartjolling.github.io.git
cd bartjolling.github.io
bundle install
bundle exec jekyll serve
```

The site is then available at http://localhost:4000
