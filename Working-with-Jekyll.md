# Using Jekyll
### BaseURL
BaseURL is the GH Pages URL. This ensures that file paths are relative to wherever the site is being served. 
- Set the `BaseURL` in `config.yml`
- Use `baseURL` by like this: `{{site.baseurl}}`
- To start the server run `jekyll serve --watch --baseurl ""` 
  - This resets `baseURL` to nothing. This means that it works locally and when you push it to GitHub it will work appropriately. 
### CodeKit + Jekyll
- set CodeKit to use an external server
- in `config.yml` add `config.codekit3` to the list of excluded files. 
# Deploying to GH-Pages
- 
# Resources
- [Jekyll](https://jekyllrb.com/)
- [Best Tutorial Series I've Found for Jekyll](https://www.youtube.com/playlist?list=PLWjCJDeWfDdfVEcLGAfdJn_HXyM4Y7_k-)
- [Jekyll + Netlify CMS](https://www.youtube.com/user/acinteractivedesign/playlists)
- [Cloud Cannon Tutorial](https://learn.cloudcannon.com/)
- [Forestry.io CMS](https://forestry.io/)