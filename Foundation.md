Foundation
====

http://foundation.zurb.com/

Example Project
----

Offical libsass template project: https://github.com/zurb/foundation-libsass-template

1. Follow the quick start guide https://github.com/zurb/foundation-libsass-template#quickstart
2. Open the project in Brackets File > Open Folder...
3. Add a `.brackets.json` (see below) file at the root of the project and setup the `includePaths` to pull in foundation: 
4. Make some change to `scss/app.scss`
5. See compiled CSS and source map in `css/app.css` and `css/app.css.map`
6. DONE!

.brackets.json
----

```
{
    "path": {
        "scss/app.scss": {
            "sass.enabled": true,
            "sass.options": {
                "includePaths": [
                    "../bower_components/foundation/scss/"
                ],
                "outputDir": "../css/",
                "imagePath": null,
                "sourceComments": "map",
                "outputStyle": "nested"
            },
            "linting.collapsed": false
        }
    }
}
```