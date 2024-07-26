# The site
The site is a static pages site, running on GitHub Pages and built using Jekyll with the "minimal-mistakes" theme.

## The site repository
The files that make up the website are all kept in this _Github_ repository. If you want to add to the site or change anything, clone a copy of the repository in the usual _Github_ manner. The usual way to do that it so execute from the command line the command: `git clone git@github.com:hobarthackerspace/hobarthackerspace.github.io.git` and then open the directory that is created.

You can edit or add files in this directory. To publish your changes, you need to commit the changes to you local repository anad then push them to the "main" branch on the Github site.

## The site directory structure
The site directory follows the standard Jekyll structure. See [jekyllrb.com/docs/structure/](https://jekyllrb.com/docs/structure/) for details.

The majority of the site's web pages are beneath the `_pages` directory, and the structure of that directory follows the struture of the website's pages. Webpage images, attached documents and other files that are linked to or included on pages are stored in subdirectories of the `assets` directory.


## Editing or creating pages
Pages are laid out using Markdown (as is this wiki). 
If you aren't familiar with Markdown, fuss not - there are lots of guides and WYSIWYG editors available, plus there's a great tool ("[`pandoc`](https://pandoc.org/MANUAL.html)") which will convert (almost) any common word processor output to Markdown.

Each page file has a section at the top (the "Front matter") which provides critical metadata: the page title, rendering template and location within the site.

more to come ...