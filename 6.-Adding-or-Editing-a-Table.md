The SAC website contains several tables which can be added / edited using Markdown. Alternatively, the tables can be created using conventional HTML syntax using the online [HTML Table Generator](https://www.tablesgenerator.com/html_tables). It is best to use HTML tables for more complicated tables.

### Using Markdown Tables
The online [Markdown Table Generator](https://www.tablesgenerator.com/markdown_tables) can be used to create simple tables in Markdown. In general, the basic syntax for a Markdown table is show below:  

* Basic Markdown table syntax
```
| row-1/column-1 | row-1/column-2 |
| row-2/column-1 | row-2/column-2 |
```
* Basic Markdown table with header syntax:
```
| header/column-1 | header/column-2 |
|--
| row-1/column-1 | row-1/column-2 |
| row-2/column-1 | row-2/column-2 |
```
* Basic Markdown table with footer syntax:
```
| row-1/column-1 | row-1/column-2 |
| row-2/column-1 | row-2/column-2 |
|==
| footer-row |
```

Table cells containing multiple lines (such as lists or paragraphs) require inline HTML syntax as Markdown tables do not have support for multiple lines.

* Table with multiple lines (the `<br/>` HTML tag refers to a 'line break' which essentially creates a new line)
```
| row-1/column-1 | row-1/column-2/line1<br/>row-1/column-2/line2<br/>row-1/column-2/line3 |
| row-2/column-1 | row-2/column-2/line1<br/>row-2/column-2/line2 |
```

* Table with lists require the `{::nomarkdown}` attribute tag so that any content within the `{::nomarkdown}{:/}` tags are interpreted as HTML syntax. Un-ordered lists in HTML open with `<ul>` and close with `</ul>`. Ordered lists in HTML open with `<ol>` and close with `</ol>`. Each item in the list opens with `<li>` and closes with `</li>`.
```
| row-1/column-1 | {::nomarkdown}<ul><li>item1</li><li>item2</li><li>item3</li></ul>{:/} |
| row-2/column-1 | row-2/column-2/line1<br/>row-2/column-2/line2 |
```

Tables are styled according to the default Isomerpages template. For certain customised tables in the SAC website, customisation names (or HTML classnames) like `{: .customised-table-name}` or `{: #customised-table-unique-identifier}` are used in conjunction to style the tables, and are placed in front of the Markdown table syntax.

```
{: .customised-table-name}
| row-1/column-1 | row-1/column-2 |
| row-2/column-1 | row-2/column-2 |
```