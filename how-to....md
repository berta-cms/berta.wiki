*How to add Facebook _like_ buttons, comments, twitter feed etc*

There are two ways how add (embed) elements from facebook, twitter ad such.

1) if embed code contains `<iframe>` then just open description field, choose HTML in upper right corner and paste the code. This is the simplest method. Unfortunately not all services provide this option. Example: 

    peace of simple code

2) if your embedding code has `<script>` in it, that means some JavaScript will be executed. This is more tricky, because if the code is somehow wrong, it can damage or erase the content of your website. To add JavaScript code go to _Settings > Other settings > Javascript include_ field. In this field enter the JavaScript part of the code, but in description paste HTML code.  Follow our examples, if you not sure what are you doing.

##Add Facebook Like button

Use code above and edit values there or use this http://developers.facebook.com/docs/reference/plugins/like[Like button builder]. If something goes wrong simply delete it and start again.
_Javascript include_ field should contain code like this:

    <div id="fb-root"></div>
    <script>(function(d, s, id) {
      var js, fjs = d.getElementsByTagName(s)[0];
      if (d.getElementById(id)) {return;}
      js = d.createElement(s); js.id = id;
      js.src = "//connect.facebook.net/en_GB/all.js#xfbml=1";
      fjs.parentNode.insertBefore(js, fjs);
    }(document, 'script', 'facebook-jssdk'));</script>

The code you paste in description field of your entry should be like this:
    
    <div class="fb-like" data-href="www.berta.me" data-send="true" data-width="450" data-show-faces="true"></div>


### Add Facebook comments

### Add twitter feed
_elementID_ - replace with HTML element ID

_your_twitter_account_ - place with your twitter account
----
    <script src="http://widgets.twimg.com/j/2/widget.js"></script>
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
         links: '#4aed05'
       }
     },
     features: {
       scrollbar: false,
       loop: false,
       live: false,
       behavior: 'all'
     }
    }).render().setUser('twitter').start();
    </script>`

----
### Add disqus comment field

### Add Tumblr page