## Static Hosting

Many static website solutions will compile websites using a dedicated container/VM, however they will run into errors such as not being able to find the public directory because this repository is configured to serve the static files in conjunction with proxies and databases.

---

Known services that website-aio can't be deployed to:

### Vercel

Vercel is able to build Holy Unblocker, however it won't start because Vercel is a [static host](#static-hosting).

### Cloudflare Pages

Cloudflare Pages is able to build Holy Unblocker, however it won't start because Cloudflare Pages is a [static host](#static-hosting).

### Koyeb

Koyeb isn't able to build Holy Unblocker because submodules and their dependencies aren't cached which will result in any builds reusing the install cache to fail. When the website is built the first time (cache isn't being reused) and started, Koyeb will report the deployment to be unhealthy because NodeJS will crash.
