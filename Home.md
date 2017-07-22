# Driven 2017 BrazosOpen Lab Manual

## Background
BrazosOpen is an Open Source UI framework built on Angular JS v1.?.? The look and feel is based on the same [Bootstrap](http://getbootstrap.com/) adaptation as Brazos UI for IBM BPM that most BP3 customers have come to know and love. 

BrazosOpen was designed to be process engine agnostic, meaning it can be used on open source BPM platforms such as Camunda and Activiti, as well as enterprise IBM BPM. In addition to the process-centric applications, BrazosOpen can be used for utility web services that can live outside your BPM environment, perhaps a BPM dashboard or customer facing interface that would need to be accessed outside the firewall. This lab is meant to equip you with the tools and understanding to achieve the latter use case (BUI outside BPM).

# Instructions

## Part 1: Install all dependencies and validate app deployment.

1) If you haven't done so already, open your terminal or command line interface, and navigate to your root directory

```cd ~/```


2) Clone this project locally

```abretz-2:~ abretz$ git clone https://github.com/aaronbretz/brazos-open-lab```

3) Navigate to the project directory

```cd brazos-open/driven-2017```

4) Deploy the application to localhost

```abretz-2:~ abretz$ mvn clean install spring-boot:run```

5) Open web browser and go [http://localhost:8080/brazos/index.html](http://localhost:8080/brazos/index.html)

6) Validate you have a webpage that looks similar to the image below


## Part 2: Build interface to display a band's tour dates and locations

#### `<bz-table>`
Navigate to index.html file located in the /src/main/resources through a file browser and open it in your text editor or IDE.

First we will add our table with some standard row/column formatting around it. Paste the following lines after the the opening `<bz-template>` tag:

``` HTML
<bz-row>
    <bz-table  tabledata="events" global-search="false" show-pagination="false">
    </bz-table>
</bz-row>
```
So that your index.html file looks like this:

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

Go ahead and save your index.html file, return to your browser and refresh [http://localhost:8080/brazos/index.html](http://localhost:8080/brazos/index.html). You should see a blank table with no columns. Before we add columns, read through the explanation for each of the options added to the `<bz-table>` control.

* `tabledata="events"` : The table will be bound to an array of JSON objects, which will be returned from a boundary event, which we will create shortly.
* `global-search="false"` : This argument specifies whether to include a search bar to filter results by. Simply change to `global-search="true"` to enable the search bar.
* `show-pagination="false"` : This argument specifies whether or not to paginate the tables, giving the user the option to have 5, 10, or 25 rows per page.

Next, lets add the following columns to our table:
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

#### `<bz-service-call-boundary-event>`

In order to populate our table with dynamic data, we're going to need to run a script. We will invoke this script using a boundary `<bz-service-call-boundary-event>`.