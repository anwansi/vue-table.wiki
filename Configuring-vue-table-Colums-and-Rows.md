# vue-table

A guiding principle behind the configuration, implementation, and population of any good table widget is to make a distinction between a cell's `value`, which is always a primitive and is used for sorting and filtering, and a cell's `display-value`, which is purely cosmetic.

Minimally, an application must supply a `columns` configuration to generate the table's columns and an array of `rowData` to populate its rows.  The `rowData` supplies cell values and display values.  In all cases, the display values are optional; without them, some default formatting treatment of the value is presented in each cell, and this default treatment can be controlled by the column definition.

The following documentation describes completely how to define columns and rows to meet most functional and formatting needs.

Because the table is a VueJS component, it is assumed that the developer understands Vue component conventions and nomenclature.

## Table props

### (Array) columns

An array of column configuration objects, where each object must include an ID (unique to the table), a name, and a type.  A format object may also be included with various formatting options depending on the type.  For example,

```
[
    {
        id     : 'age',
        name   : 'Age',
        type   : 'number',
        format : { numberInteger : true }
    },
    {
        id     : 'first_name',
        name   : 'First Name',
        type   : 'string',
        format : { stringTitle : true }
    },
    {
        id     : 'employed',
        name   : 'Employed',
        type   : 'boolean',
        format : {
            booleanTextMap : {
                'true'  : "Yes",
                'false' : "No"
            }
        }
    }
]
```

The type is critical to sorting and must be one of three primitives: string, number, or boolean.

Optional formatting options vary by type and are as follows:

#### Format Options (type=boolean)

Without any format options, a cell in a boolean column will display a circle icon followed by text.  If the row data value for the column is true, the icon will be green; otherwise, it will be red.  The text will be 'True' or 'False', depending on the row data value for the column.

- booleanTextMap: An object the describes the text to use for each of the values 'true' and 'false', e.g.
 ```
    booleanTextMap : {
       "true"  : "Yes",
       "false" : "No"
    }
```

#### Format Options (type=number)

If the row data is not a number, then the cell's display value will always be empty.

- **numberInteger**: An integer value is to be displayed in the cell.   If the row data provides a float, then the rounded value will be used.

#### Format Options (type=string)

- **stringLower**: The value displayed in the cell will be lowercased.
- **stringUpper**: The value displayed in the cell will be uppercased.
- **stringTitle**: The value displayed in the cell will be converted to title case.  Title case means the following:
    - Capitalize the first and last words of the string.
    - Do not capitalize articles, conjunctions, and prepositions.
    - If any word contains capital letters after the first character, the word will not be capitalized, since it's likely to be an acronym or other unusual construction.


### (Boolean) canSelect
Determines if the table should have a separate, system-generated column for row selection.  When this setting is true, the column will always appear, and a checkbox will be displayed for each row by default.  However, individual row data can specify that no checkbox should appear.
