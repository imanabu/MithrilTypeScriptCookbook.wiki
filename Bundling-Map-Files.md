## Problem

I want to bundle .map files with browserify, but it does not consume the map files.

## Fix

Still investigating, but the basic gist of this is;

* npm install -save-dev sourceify

Then in your package.json add;

    ...},
      "browserify": {
        "transform": [
          "sourceify"
        ]
      }

Still being written/investigating this solution. Results not guaranteed.



