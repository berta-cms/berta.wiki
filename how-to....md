# How to add Facebook _like_ buttons, comments, twitter feed etc

## There are two ways how add (embed) elements from facebook, twitter ad such.

1) if embed code contains `<iframe>` then just open description field, choose HTML in upper right corner and paste the code. This is the simplest method. Unfortunately not all services provide this option.

2) if your embedding code starts with `<script>` it means some JavaScript will be executed. This is more tricky, because if the code is somehow wrong, it can damage or erase the content of your website. To add JavaScript code go to _Settings > Other settings > Javascript include_ field. In this field enter the JavaScript part of the code, but in description paste HTML code.  Follow our examples, if you not sure what are you doing.

### Add Facebook Like button
Javascript include field should contain code like this:
`<script src="http://widgets.twimg.com/j/2/widget.js"></script>
<script>
new TWTR.Widget({
  version: 2,
  type: 'profile',
  rpp: 4,
  interval: 30000,
  width: 250,
  height: 300,
  theme: {
    shell: {
      background: '#333333',
      color: '#ffffff'
    },
    tweets: {
      background: '#000000',
      color: '#ffffff',
      links: '#e6caca'
    }
  },
  features: {
    scrollbar: false,
    loop: true,
    live: false,
    behavior: 'default'
  }
}).render().setUser('berta_cms').start();
</script>`

The code you paste in description field of your entry should be like this:
`<p>Entry text, and like button inside.</p>
<div data-show-faces="true" data-width="450" data-send="true" data-href="http://test.berta.lv/custom-js" class="fb-like fb_edge_widget_with_comment fb_iframe_widget"><span><iframe src="http://www.facebook.com/plugins/like.php?api_key=159384537478450&amp;channel_url=https%3A%2F%2Fs-static.ak.fbcdn.net%2Fconnect%2Fxd_proxy.php%3Fversion%3D3%23cb%3Df2db4d3b5c%26origin%3Dhttp%253A%252F%252Ftest.berta.lv%252Ff266e462c%26relation%3Dparent.parent%26transport%3Dpostmessage&amp;extended_social_context=false&amp;href=http%3A%2F%2Ftest.berta.lv%2Fcustom-js&amp;layout=standard&amp;locale=en_GB&amp;node_type=link&amp;sdk=joey&amp;send=true&amp;show_faces=true&amp;width=450" class="fb_ltr" title="Like this content on Facebook." style="overflow-x: hidden; overflow-y: hidden; width: 450px; height: 29px; border: initial none initial;" scrolling="no" name="f3e40b1774" id="f2c403976"></iframe></span></div>`

Use code above and edit color values and user name or use this Like button builder from Facebook (link?). If something goes wrong simply delete it and start again.
