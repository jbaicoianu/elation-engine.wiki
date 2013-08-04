First, set up the Elation Engine so it's accessible to the web

```
# clone core Elation library, somewhere outside of your web root
git clone -b next https://github.com/jbaicoianu/elation.git
cd elation
# initialize it for web usage
./elation web init

# add Elation Engine as a submodule
git submodule add https://github.com/jbaicoianu/elation-engine.git components/engine
# enable the engine component
./elation component enable engine

# now symlink the elation/htdocs directory somewhere within your webroot
cd /var/www
ln -s ~-/htdocs elation
```

