This feature allows you to set specific resources to a sidebar list.

![Featured Posts](https://github.com/modxcms/flatso/blob/master/screenshots/featured-posts.jpeg)

**This feature is only available on LISTINGS**

It is called in the chunk `mxt.listing_aside_flatso`

```
    [[*fpost_ids:notempty=`
    &lt;div class="aside--widget">
        &lt;h3>[[++cc_featured_title]]</h3>
        &lt;div class="aside--widget--inner">
            [[getResources?
            &parents=`-1`
          &resources=`[[*fpost_ids:is=`default`:then=`[[++mxt.default_fposts]]`:else=`[[*fpost_ids]]`]]`
            &sortdir=`ASC`
            &tpl=`tpl.feature_featured_posts_sidebar_[[++mxt.theme]]`
            &includeTVs=`1` &processTVs=`1` &tvPrefix=`tv.`
            ]]
        </div>
    </div><!--eof widget-->
    `]]
```