This feature allows you to set specific resources to a sidebar list.

![Featured Posts](https://github.com/modxcms/flatso/blob/master/screenshots/featured-posts.jpeg)

**This feature is only available on LISTINGS**

It is called in the chunk `mxt.listing_aside_flatso`

```
    [[*fpost_ids:notempty=`
    <div class="aside--widget">
        <h3>[[++cc_featured_title]]</h3>
        <div class="aside--widget--inner">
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

The Row chunk is `tpl.feature_featured_posts_sidebar_flatso`

```
    <div class="feat--post clearfix">
    [[+tv.page_img:notempty=`&lt;a href="[[~[[+id]]]]">&lt;img class="feat--post--img" src="  [[+tv.page_img:phpthumbof=`w=100&zc=1`]]" alt="[[+pagetitle]]"></a>`]]
    <h4><a href="[[~[[+id]]]]" title="[[+pagetitle]]">[[+menutitle:default=`[[+pagetitle]]`]]</a></h4>
    <p class="light">[[+publishedon:strtotime:date=`%B %e, %Y`]]</p>
    </div>
```

You can change the "**Featured Posts Title**" in Client Config
