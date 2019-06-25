# Using Jekyll
### BaseURL
BaseURL is the GH Pages URL. This ensures that file paths are relative to wherever the site is being served. 
- Set the `BaseURL` in `config.yml`
- Use `baseURL` by like this: `{{site.baseurl}}`
- To start the server run `jekyll serve --watch --baseurl ""` 
- - This resets `baseURL` to nothing. This means that it works locally and when you push it to GitHub it will work appropriately. 
# Deploying to GH-Pages
- 
# Resources
- [Jekyll](https://jekyllrb.com/)
- [Best Tutorial Series I've Found for Jekyll](https://www.youtube.com/playlist?list=PLWjCJDeWfDdfVEcLGAfdJn_HXyM4Y7_k-)
- [Cloud Cannon Tutorial](https://learn.cloudcannon.com/)
- [Forestry.io CMS](https://forestry.io/)