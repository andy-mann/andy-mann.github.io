# Andrew Mann's Blog

Hand-maintained static HTML, published with GitHub Pages from this repository.

## Add a post

The owner sends the new post as Markdown. Update the site by hand:

1. Copy `templates/post.html` to `posts/short-slug.html`.
2. Fill in the title, date, description, and body. Convert the Markdown to HTML.
3. Add the new post to the list in `index.html`, newest first.
4. Commit and push. GitHub Pages publishes the HTML files as they are. There is no site generator.

Keep `.nojekyll` in the repository root so GitHub Pages does not run Jekyll.
