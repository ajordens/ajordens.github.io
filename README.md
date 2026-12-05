# Adam Jordens

Personal site and writing archive for [www.jordens.org](https://www.jordens.org). GitHub Pages builds the site with Jekyll from this repository.

## Preview locally

Use Ruby 3.3 and Bundler. The `github-pages` gem matches the hosted build environment.

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000`. Run `JEKYLL_ENV=production bundle exec jekyll build` to check the production build.

## Maintain the archive

- Add posts to `_posts/`. Keep existing `permalink` values when editing old posts so external links still work.
- Edit `_data/selected_writing.yml` to change the homepage picks. Use each post’s permalink as its `url`.
- The writing archive at `/writing/` groups every post by publication year. The original numbered archive pages remain available with their original posts. Medium imports use `hidden: true` to exclude them only from that legacy pagination.
- Posts republished from Medium keep their original dates and link back through `source_url`. The imported images are stored in `public/images/medium/`.
- The Atom feed remains at `/atom.xml`. Its feed ID and the original posts’ entry IDs use the old domain so subscribers do not see duplicate entries.

The previous design used [Hyde](https://github.com/poole/hyde) by Mark Otto. See [LICENSE.md](LICENSE.md).
