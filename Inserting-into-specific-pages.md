**Someone asked the question:**

Do you know of a way that this could be set to only show up in certain posts? Like maybe some sort of script added to specific posts where I would want a TOC?

---

**My response:**

Assuming you add the script to your site, and add a reference to the script in default.hbs like I described above, then you should be able to insert a "markdown" block into Ghost and add code like this. You'll need to change it to look for whatever element you want to insert the toc near.

<pre>
<script type="text/javascript">
    window.addEventListener("DOMContentLoaded", function() {
        var element = document.getElementsByClassName("post-thumbnail")[0];
        element.insertAdjacentHTML('afterend', getTocMarkup(document));
    }, false);
</script>
</pre>

That's a little cumbersome though. You could also add the above snippet as a new function in the toc.js file:

<pre>
function insertTocMarkup(document) {
    window.addEventListener("DOMContentLoaded", function() {
        var element = document.getElementsByClassName("post-thumbnail")[0];
        element.insertAdjacentHTML('afterend', getTocMarkup(document));
    }, false);
}
</pre>

Then do a `ghost restart` and all you'll have to insert directly into posts is:

<pre>
<script type="text/javascript">
    insertTocMarkup(document);
</script>
</pre>

There might be a more handlebars'ish way to do this, like adding a new helper so all you had to do was insert <code>{{toc}}</code> into certain posts, but I don't understand it well enough yet to suggest how.