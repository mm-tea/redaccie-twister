# THIS REPOSITORY IS ARCHIVED
I have found out that people using the template provided actually makes laying them out _more_ difficult, not less. Additionally, it's better if you are not thinking about layout while writing your article, as the layout should serve the contents rather than the other way around.

If you still want to write your article in typst, please consider writing a plain typst file with no specific TWISTER package for the formatting.

If your article by its very nature contains a lot of formatting as a gimmick, please reach out to me (or whoever the current TWISTER layout person is) to discuss how to do that.

# redaccie-twister
A template for writing TWISTER articles in typst.

## Installing the template

Clone (download) this repository into your local packages folder.
- For me, this is at `~/.local/share/typst/packages/local/`. (So after installing, the complete path to this README should be `~/.local/share/typst/packages/local/redaccie-twister/README.md`)
- On Windows, idk, you’ll have to figure it out. If you do, it would be awesome if you submit a pull request changing this file to explain where it goes.

## Using the template

You can create a new article from the command line by running `typst init @local/redaccie-twister article` from a folder where you store your articles. This will create a folder named `article` with a file inside named `article.typ`, where you can write your article.

You can also change the `article` in the command to something else, to name the created folder with say, your article title. For example, `typst init @local/redaccie-twister "i don't like endings"` would create a folder named `i don't like endings`.

Happy typsting!

### Known problems
- Author name appears higher than intended. This only affects the template, in the final TWISTER the title and author name will not overlap.
