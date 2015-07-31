A hero is setup for *Listings* and *Pages* above the `<main>` section.

Turn on the **Hero** by checking **Show Banner Image** and uploading an image to **Page Image**

```

[[*hero_banner:is=`yes`:then=`&lt;div class="hero--banner" style="background-image: url([[*page_img]]);">
    [[++cc_logo:notempty=`<img src="[[++cc_logo]]" alt="[[++site_name]]" class="logo">`]]
</div>`]]

```

 - The Hero will show the **Logo** value from the client config input


