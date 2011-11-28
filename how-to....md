# How to add Facebook _like_ buttons, comments, twitter feed etc

## There are two ways how add (embed) elements from facebook, twitter ad such.

1) if embed code contains `<iframe>` then just open description field, choose HTML in upper right corner and paste the code. This is the simplest method. Unfortunately not all services provide this option. Example: 

`peace of simple code```

2) if your embedding code starts with `<script>` it means some JavaScript will be executed. This is more tricky, because if the code is somehow wrong, it can damage or erase the content of your website. To add JavaScript code go to _Settings > Other settings > Javascript include_ field. In this field enter the JavaScript part of the code, but in description paste HTML code.  Follow our examples, if you not sure what are you doing.

### Add Facebook Like button
_Javascript include_ field should contain code like this:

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
403976"></iframe></span></div>`

Use code above and edit color values and user name or use this Like button builder from Facebook (link?). If something goes wrong simply delete it and start again.

### Add Facebook comments

### Add twitter feed

### Add disqus comment field

### Add Tumblr page