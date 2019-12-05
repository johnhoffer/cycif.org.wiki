- Here's how to: [create images](Create-Images) for a new paper.
- Here's how to: [configure a figure](Configure-Figure) for a new paper.

#### Here's how to run your own instance of the viewer:

First, install Ruby on [Ubuntu](https://jekyllrb.com/docs/installation/ubuntu/), [Mac](https://jekyllrb.com/docs/installation/macos/#install-ruby), or [Windows](https://rubyinstaller.org/). Then, In a command-line console, enter the following commands.
```
git clone git@github.com:labsyspharm/cycif.org.git
cd cycif.org
gem install jekyll bundler
bundle exec jekyll serve
```

Then, open a web browser to [`http://localhost:4000`](http://localhost:4000)