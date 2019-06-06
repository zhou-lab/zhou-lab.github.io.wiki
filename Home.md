# Local test
docker run -ti --entrypoint=/bin/sh -p 4000:4000 --name beautiful-jekyll -v "$PWD":/srv/jekyll beautiful-jekyll
jekyll serve