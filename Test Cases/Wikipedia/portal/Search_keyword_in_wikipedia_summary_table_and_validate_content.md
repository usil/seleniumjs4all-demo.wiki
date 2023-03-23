
# Wikipedia - menu - Advanced options should exist

<table>
    <tr> 
        <th>System</th>
        <th>Menu</th>
        <th>Option</th>
        <th>Test case</th>
        <th>Test case id</th>
    </tr>
    <tr> 
        <td>Wikipedia</td>
        <td>portal</td>
        <td>portal</td>
        <td>Search_keyword_in_wikipedia_summary_table_and_validate_content</td>
        <td>2207e21e-fbd3-4441-9ac6-9aaa3ab219c5</td>
    </tr>
</table>

## Description

```text
This test validates if exist column name and column value in wikipedia
```

## Expected Result

```text
Validate existence of column and value
```

## Inputs

<table>
    <tr> 
        <th>variable</th>
        <th>description</th>
        <th>options</th>
        <th>example</th>
    </tr>
    <tr> 
        <td>base_url</td>
        <td>URL where the current web page is located.</td>
        <td>https://es.wikipedia.org/wiki/Wikipedia:Portada</td>
        <td>https://es.wikipedia.org/wiki/Wikipedia:Portada</td>
    </tr>
    <tr> 
        <td>wordSearch</td>
        <td>word to search for in wikipedia</td>
        <td>Universidad San Ignacio de Loyola</td>
        <td>Universidad San Ignacio de Loyola</td>
    </tr>
    <tr> 
        <td>columnName</td>
        <td>column name to search in wikipedia summary table</td>
        <td>Presidente</td>
        <td>Presidente</td>
    </tr>
    <tr> 
        <td>columnValue</td>
        <td>column value to search in wikipedia summary table</td>
        <td>Raúl Diez Canseco Terry</td>
        <td>Raúl Diez Canseco Terry</td>
    </tr>
</table>

## Actions

<table>
    <tr> 
        <th>N°</th>
        <th>Instructions</th>
        <th>Result</th>
    </tr>
    <tr> 
        <td>1</td>
        <td>Enter page</td>
        <td></td>
    </tr>
    <tr> 
        <td>2</td>
        <td>Search for the word "San Ignacio de Loyola University"</td>
        <td> 
        </td>
    </tr>
     <tr> 
        <td>3</td>
        <td>Click on the first result</td>
        <td></td>
    </tr>
    <tr> 
        <td>4</td>
        <td>Find the summary table and ***compare*** the column and its result with the inputs sent "columnName", "columnValue"</td>
        <td></td>
    </tr>
</table>

## Authors

<table>
    <tr> 
        <th>Name</th>
        <th>Mail</th>
        <th>Last update</th>
    </tr>
    <tr> 
        <td>Diego Ramos</td>
        <td></td>
        <td>23/03/2023</td>
    </tr>
</table>