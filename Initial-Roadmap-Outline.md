## The purpose for this plugin:

Metasherpa intends to be transparent and collaborative.  This extends into the articles we write and so we want to do all our article prep in public with the hopes that users will contribute to those articles.  To do so we need a plugin that will facilitate this.  With this in mind, this WordPress plugin will do the following things:

- Read articles from a repository on Github and publish them as posts on a WordPress site.
- The posts will start as draft status.
- Any updates to the article on Github will result in updates to the post.
- An editor with `publish_post` capabilities, can select one of the posts to publish and when they publish one of the *linked* posts that locks it so it no longer gets automatically updated from github (any future edits will have to happen from within the wp install).

## Some technical considerations:

- Articles on Github are written in markdown.  We like markdown and it makes for quick content writing. This means that we'll need a markdown to html conversion library to do the converting when its updated in WP.
- Need to have settings for connecting the repo that will serve as the public "article" repository.
- Need to have a method for linking a post to a specific article in the repository.
- Need to have a method for triggering a post update.  Maybe have a hook set by the plugin so that when the repo is updated, the Github api fires off a webhook that triggers an update on the site?
- Need to have some way of "locking" a post when the final draft is being readied for publishing by the editor (images/media added etc.)
- Speaking of which, in article prep how do we decide what images to be included with an article?  What about other media such as links to video/audio etc?  That needs to be worked out.  I think initially they could be indicated by placeholders in the article content, and then final publishing involves uploading/inserting those images.




