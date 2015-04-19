[Jekyll](https://github.com/jekyll/jekyll) is a simple, blog aware, static site generator (documented [*here*](https://github.com/jekyll/jekyll/wiki) & [*here*](http://jekyllrb.com/docs/home/)).


index.html    
```ruby
---
layout: default
title: HYIP World
---
```

_layouts/default.html    
```
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>{{ page.title }}</title>
        .....
```