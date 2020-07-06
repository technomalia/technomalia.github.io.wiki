# Technomalia Notices

We're just waiting now for Tara's design/layout/colours so I can start coding the site to match, since I doubt she'll be giving me ready-to-go ```/css/```and ```/images/``` folders that I can just 'drop-in' and it's done so whatever format those design/layouts/colours come to me in will still need to be manually added to the pages and the style-sheet completely re-written to theme the site.

Waiting waiting waiting *yawn* ..

Have to say though too this is the first time I've encountered this thing called markdown and I love it.

Spooky by it's coincidence, I <i>invented</i> a style of markdown on my own personal site to save me needing to create a front-end editor and I <i>italicized</i> the word <i>invent</i> because I can kind of get away with stating that, since I had absolutely no idea such a thing existed when I created my own and didn't think of it as 'markdown', but as 'Short-codes'.

The only difference is mine is simpler: with a content_injection() module I wrote in PHP, I am able to edit data-files I've given the extension *.diary (because my site is primarily an online diary) so that rather than messing around having to constantly add HTML tags to every line I write, I just add lines to these *.diary files (which are just plain text) that go like this..

For standard paragraphs, I'll write ```par:::Whatever text I want to have in that paragraph``` and the content_injection() module will read that line in, split each line at the ```:::``` then if the first value returned in the PHP split() function is "par" it'll add the ```<p></p>``` tags to the page as it's loading then move on to the next time in the *.diary file..

I've created several other short-codes in my own "Markdown" including ```img:::``` for images that allows me to simple paste the URL to an image and my PHP script adds all the HTML yeah .. interesting.

Like, here's an actual daily update I wrote a few days ago - copy/pasted straight from the ```*.diary``` file, which are the <i>only</i> files I need to edit now I've created the content_injection() module to do the HTML tags for me:

```
tim:::2:10 PM
par:::I forgot to post this the other night I was in such a rush to upload everything and submit 
the assignment before 18:00: the beans that comprise our basic Magic Beans Primary colours..
par:::Using an official, proprietary Pantone palette, for the most vivid colour possible.
img:::https://psychaesthetic.net/photobox/images/2020/07/02/the-beans.png
```

You see it's basically a simplified version of markdown that allows me to edit my site without having to dick around with HTML tags and makes updating my bespoke, hand-coded site much, <b>much</b> easier for me!

God I'm clever :)