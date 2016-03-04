Intermix uses [JSDOC](https://github.com/jsdoc3/jsdoc) to produce API documentation. It parses the code rather then just the comment blocks resulting in fewer comment lines and is highly customizable. There is [lots of documentation](http://usejsdoc.org/) around for this tool.

## Guildlines

### Classes

Should begin with the description of the class. It should have a constructor and parm (if any) tags:

    /**
     * Represents a book.
     * @constructor
     * @param {string} title - The title of the book.
     * @param {string} author - The author of the book.
     */
    function Book(title, author) {
    }


### Methods

### Properties