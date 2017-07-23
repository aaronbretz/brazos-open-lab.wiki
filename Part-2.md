# Configure a table

#### `<bz-table>`
Navigate to index.html file located in the /src/main/resources directory, opening it in your text editor or IDE.

First we will add our table with some standard row/column formatting around it. Paste the following lines after the the opening `<bz-template>` tag:

``` HTML
<bz-row>
    <bz-table  tabledata="events" global-search="false" show-pagination="false">
    </bz-table>
</bz-row>
```
Your HTML file should now have this inside the `<bz-template>`:

``` HTML
<bz-template bz-title="BrazosOpen"
             bz-subtitle="Driven 2017 Lab"
             override-content="bz-template-content.html"
             alerts="alerts" close-alert='closeAlert'>
    <bz-row>
        <bz-table  tabledata="events" global-search="false" show-pagination="false">
        </bz-table>
    </bz-row>
</bz-template>
```

Go ahead and save your index.html file, return to your browser and refresh [http://localhost:8080/brazos/index.html](http://localhost:8080/brazos/index.html). You should see a blank table with no columns. 

Before we can add columns, it's important to take a moment to understand the configuration options used in our `<bz-table>`.

* `tabledata="events"` : The table will be bound to an array of JSON objects, which will be returned from a boundary event that we will create in Part 3.
* `global-search="false"` : This argument specifies whether to include a search bar to filter results by. Simply change to `global-search="true"` to enable the search bar.
* `show-pagination="false"` : This argument specifies whether or not to paginate the tables, displaying an option of 5, 10, or 25 rows per page in the browser.

Next, add these columns to our table:
``` HTML
<bz-table  tabledata="events" global-search="false" show-pagination="true">
    <bz-column title="Location">
         <span></span>
    </bz-column>
    <bz-column title="Date" sort="date">
         <span></span>
    </bz-column>
    <bz-column title="Venue Name">
         <span></span>
    </bz-column>
    <bz-column title="Tickets">
        <span><a target="_blank">Tickets</a></span>
    </bz-column>
</bz-table>
```

Save index.html, refresh your web browser, and verify that you now have 4 columns on the empty table.

Go to [Part 3](https://github.com/aaronbretz/brazos-open-lab/wiki/Part-3).