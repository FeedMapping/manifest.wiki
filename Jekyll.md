[Jekyll](https://github.com/jekyll/jekyll) is a simple, blog aware, static site generator (documented [*here*](https://github.com/jekyll/jekyll/wiki) & [*here*](http://jekyllrb.com/docs/home/)).


_config.yml    
```ruby
encoding: utf-8
pygments: false
```

index.html    
```ruby
---
layout: default
title: HYIP World
---
```

_layouts/default.html    
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>{{ page.title }}</title>
        .....
```