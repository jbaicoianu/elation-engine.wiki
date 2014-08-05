First, set up the Elation Engine so it's accessible to the web

```
# clone core Elation library, somewhere outside of your web root
git clone -b next https://github.com/jbaicoianu/elation.git
cd elation
# initialize it for web usage
./elation web init

# add Elation Engine and Cyclone Physics as submodules
git submodule add https://github.com/jbaicoianu/elation-engine.git components/engine
git submodule add https://github.com/jbaicoianu/cyclone-physics-js.git components/physics
# enable the components
./elation component enable engine
./elation component enable physics

# now symlink the elation/htdocs directory somewhere within your webroot
cd /var/www
ln -s ~-/htdocs elation
```

