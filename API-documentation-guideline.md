Intermix uses [JSDOC](https://github.com/jsdoc3/jsdoc) to produce API documentation. It parses the code rather then just the comment blocks resulting in fewer comment lines and is highly customizable. There is [lots of documentation](http://usejsdoc.org/) around for this tool.

## Guildlines

### Classes

Should begin with the description of the class. It should have a constructor tag and a param tag
for every argument. There should be also one or more example tags to illustrate the usage:

    /**
     * Represents a book.
     * @example
     * //create a book
     * var book = new Book('1984', 'George Orwell');
     * @constructor
     * @param {string} title - The title of the book.
     * @param {string} author - The author of the book.
     */
    function Book(title, author) {
    }


### Methods

### Properties