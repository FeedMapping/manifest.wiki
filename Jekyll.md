## The Concept  

The concept of our project is to make our page could be stand as a dynamic page using data driven.  We see that this is possible using Jekyll that available behind the Github pages.   

[Jekyll](https://github.com/jekyll/jekyll) is a simple, blog aware, static site generator (documented [*here*](https://github.com/jekyll/jekyll/wiki) & [*here*](http://jekyllrb.com/docs/home/)). Jekyll is an open source program, written in Ruby by Tom Preston-Werner, GitHub's co-founder.      

In brief the basic concept as explained the [*author page*](http://tom.preston-werner.com/2008/11/17/blogging-like-a-hacker.html) could be interpreted from existence of the following files.


`_config.yml`    
```yml
encoding: utf-8
pygments: false
```

`index.html `   
```ruby
---
layout: default
title: HYIP World
---
```

`_layouts/default.html  `  
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>{{ page.title }}</title>
        .....
```

So in the case above we shall be able to define `{{ page.title }}` from the text of 'HYIP World' to any desired title remotely.


## The Jekyll executable  

Based on this [*documentation*](https://github.com/jekyll/jekyll/wiki/How-Jekyll-works). The command-line parameters, the defaults and the `_config.yml` (through `Jekyll::configuration` method) are used to create an `options` hash and then a new site is instantiated:
        
```ruby
# Create the Site  
site = Jekyll::Site.new(options)  
```

After that, it starts to watch the necessary directories if the `--auto` option was used.

```ruby
if options['auto']
  require 'directory_watcher'
  puts "Auto-regenerating enabled: #{source} -> #{destination}"
  # ...
else
  puts "Building site: #{source} -> #{destination}"
  # ...
end
```

The site is built through a call to `site.process`, the main method in the `Jekyll::Site` class. Finally, it runs the local server if `--server` was specified.

## The actual processing

The `site.process` call is responsible for doing all the work necessary to turn the files in the site's source into a site. In `lib/jekyll/site.rb`:

```ruby
def initialize(config)
  self.config = config.clone

  # Lots of configuration...

  self.reset
  self.setup
end

def process
  self.reset
  self.read
  self.generate
  self.render
  self.cleanup
  self.write
end
```

`reset` and `setup` are called during initialization of the site to reset its internal data structures and to load libraries, plugins, generators and converters, respectively. `process` delegates the work to these 6 methods:

+ reset: initialize the layouts, categories and tags hashes and the posts, pages and static_files arrays.
+ read: get site data from the filesystem and store it in internal data structures. Generators and converters are loaded.
+ generate: call each of the generators' `generate` method.
+ render: call the `render` method for each post and page.
+ cleanup: All pages, posts and static_files are stored in a `Set` and everything else (unused files, empty directories) is deleted.
+ write: call the `write` method of each post, page and static_file, copying them to the destination folder.

This makes it easy to see that a plugin is hooked into Jekyll in the `generate` and `render` stages. As seen in the [Plugins](http://jekyllrb.com/docs/plugins/) page, you only need to implement the correct methods.


## The Jekyll Plugins  

There are a lot of of beautiful plugin from many contributors listed on the plugin page above. To achieve our concept the following type of plugins are considered having a similar purpose with our target.  

* [Jekyll remote-include](http://www.northfieldx.co.uk/remote-include/): It’s like {% include file.html %} but instead of grabbing files from your includes directory it gets the file from a _remote URL_ e.g.: `{% remote_include http://static.2inspire.co.uk/img/vector.svg %}`

* [Jekyll Delicious Plugin](https://github.com/christianhellsten/jekyll-plugins) by Christian Hellsten: _Fetches and renders_ bookmarks from delicious.com e.g: `{% delicious username:x tag:design count:15 ttl:3600 %}`.The package has also a plugin that is used for fetching and rendering RSS and Atom feeds e.g: `{% rssfeed url:https://github.com/cz8s.atom count:15 ttl:3600 %}`

* [Jekyll Suggested Tweet](https://github.com/rob-murray/jekyll-twitter-plugin) by David Ensinger: A Liquid tag for Jekyll that allows for the embedding of suggested tweets via Twitter’s Web Intents API. _Content is fetched_ from the [Twitter API](https://dev.twitter.com/home) e.g: `{% twitter oembed status_url *options %}`

* [Jekyll webmention_io.rb](https://github.com/aarongustafson/jekyll-webmention_io) by Aaron Gustafson: A plugin to enable webmention integration using Webmention.io. Includes an optional JavaScript for updating webmentions automatically between publishes and, if available, in realtime _using WebSockets_: `{% webmention_count YOUR_URL %}` 
   
* [Jekyll Image Encode](https://github.com/GSI/jekyll_image_encode) by GSI: Tag that renders base64 codes of images _fetched from the web_: `<img src="{% base64 http://example.org/image.png %}" />`

* [Jekyll Debbugs](https://gist.github.com/andrewshadura/2218470): Allows _posting links_ to Debian BTS easily.

At last but not least is [Jekyll Http Basic Auth Plugin](https://gist.github.com/snrbrnjna/422a4b7e017192c284b3): Plugin to manage _http basic auth_ for jekyll generated pages and directories. The plugin creates user-, group- and .htaccess files for the http basic auth stuff to work properly. The `.htaccess` files are merged into the other jekyll generated pages. This is possible by using [jekyll_auth.rb](https://github.com/benbalter/jekyll-auth) a simple way to use Github Oauth to serve a protected jekyll site to your GitHub organization


h1. Jekyll Plugins

To install the plugins simply put them in a folder named _plugins in your project directory.

h2. Delicious

This Jekyll plugin is used for fetching and rendering bookmarks from delicious.com.

h3. Usage

This will fetch the last 15 bookmarks tagged with 'design' from account 'x' and cache them for 3600 seconds:

<pre><code>
<ul class="delicious-links">
  {% delicious username:x tag:design count:15 ttl:3600 %}
  <li><a href="{{ item.link }}" title="{{ item.description }}" rel="external">{{ item.title }}</a></li>
  {% enddelicious %}
</ul>
</code></pre>

h4. Parameters

|Name|Description|Example|
|username|delicious username|jebus|
|tag|delicious tag(s), separated by +|design, or design+tosite to fetch bookmarks tagged both design and tosite.|
|count|Number of boomkarks to fetch|15|
|ttl|The number of seconds the feed is cached|3600 caches the feed for one hour. Leave empty to always fetch feed.|

h2. Author

"Christian Hellsten":http://christianhellsten.com ("Aktagon Ltd.":http://aktagon.com)

h2. RSS/Atom Feed

This Jekyll plugin is used for fetching and rendering RSS and Atom feeds.

h3. Usage

This will fetch the last 15 entries and cache them for 3600 seconds:

<pre><code>
  {% rssfeed url:https://github.com/cz8s.atom count:15 ttl:3600 %}
    {{ item.link }}
    {{ item.day }}
    {{ item.description }} 
  {% endstatusnet %}
</code></pre>

h4. Parameters

|Name|Description|Example|
|url|Feed URL |https://github.com/cz8s.atom|
|count|Number of entries to show |15|
|ttl|The number of seconds the feed is cached 3600 caches the feed for one hour. Leave empty to always fetch feed.|3600|

h2. Author

"Christoph":http://www.kluenter.de
