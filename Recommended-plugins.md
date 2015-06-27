### Contents

 1. [Varnish HTTP Purge](#varnish-http-purge)
 2. [Redis Object Cache](#redis-object-cache)
 3. [TinyPNG](#tinypng)
 4. [RICG Responsive Images](#ricg-responsive-images)

# Recommended plugins

Looking to push the performance of your server even further? Then you should take a look at the following plugins. They'll make your already-superpowered WordPress server superpowered-er!

## Varnish HTTP Purge

While Varnish has a solid WordPress configuration, it can't detect when you're making changes to posts. The
"[Varnish HTTP Purge](https://wordpress.org/plugins/varnish-http-purge/)" plugin notifies Varnish when you make changes to existing posts. It'll tell it to purge the relevant pages from the cache. This ensures that visitors
always see the up-to-date post content.

## Redis Object Cache

Your server comes preconfigured with Redis, but the object cache isn't installed by default. To use the
object cache, you'll need to install [this plugin](https://wordpress.org/plugins/redis-cache/).

## TinyPNG

Your site might still feel slow even with the best configuration possible. That's because your visitors
still need to download images on your page. If they aren't compressed, this can be an issue that affects
performance. [TinyPNG](https://wordpress.org/plugins/tiny-compress-images/) takes care of that. It's
[been found](https://www.mattcromwell.com/battle-of-the-image-compression-wordpress-plugins/) to give the
best result in terms of compression.

## RICG Responsive Images

Even with proper compression, your site might still feel slow on mobile devices. You want to make sure that you use the right image for the right devices. The "[RICG Responsive Images](https://wordpress.org/plugins/ricg-responsive-images/)" plugin will take care of all of that for you.