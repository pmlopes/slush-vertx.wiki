## Write the templates
First of all, locate where are templates of your generator. Then create a new directory with the name of your language.

Before start writing the templates, read the templates of other languages of the same generator. You can use these as start point. 

Now you are ready to write templates. Follow the (http://handlebarsjs.com/) guide to start writing the templates and remember that you have all the power of [Handlebars helpers library](https://github.com/helpers/handlebars-helpers).

## Add the language declaration to the generator
Now you are ready to declare the language inside the generator. Locate the languages metadata array (usually located inside `main.js` of the generator) and add the language metadata. Give a look at [[language metadata documentation|Slush-Vert.x-Structure#project-info-and-languages-metadata]] to understand how to write a correct language metadata

Don't forget to add correct dependencies and [[right build tools|Slush-Vert.x-Structure#build-tools]]