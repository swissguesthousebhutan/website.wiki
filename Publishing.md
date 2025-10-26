Development deployments are published on every git push:

- with Github Actions
  - https://github.com/swissguesthousebhutan/website/actions/workflows/publish.yml
- with Netlify
  - https://app.netlify.com/projects/swissguesthouse/deploys
- a Vercel deployment was also attempted, but unfortunately, doesn't work, because Python seems to be missing on the build host
  - https://vercel.com/patrick-pfeifers-projects/vercel-deployment/deployments

The production website is currently published on a cloud server, hosted by [Hetzner](https://hetzner.cloud).

So far it was done manually, as follows:

- clone the "website" repo
- adjust the "galleries" symlink to point to a local copy of the Dropbox [Swiss Guesthouse Website/Gelleries](https://www.dropbox.com/scl/fo/x0eanxzviitghqq5shpbe/AFPNQ-Yzp_tlvrmlfSqAvpo?rlkey=6no11jb7kxnycs3p8gpbi7252) folder
- install build dependencies
  - `$ make install_build_tools`
    -> see the [Makefile](https://github.com/swissguesthousebhutan/website/blob/master/Makefile) for details
- build the site
  - `$ make all`
- copy the "_site" (build output) folder to the production webserver
  - `$ rsync -avL _site/. www-data@patrickpfeifer.net:www.swissguesthouse.bt/site/.`

