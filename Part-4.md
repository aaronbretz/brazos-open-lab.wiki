# Binding data to `<bz-table>`
Remember our `output="events"` for the `<bz-service-call-boundary-event>`? And remember how we used `tabledata="events"` as a configuration option in our `<bz-table>`? 

To bind data to our `<bz-table>`, we must use the {{<var_name>}} convention inside the HTML tags we want the value. With a `<bz-table>`, our data coming from `tabledata="events"` will use the `entity` root.
Ex.
`<span>{{entity.<item_from_json_object>}}</span>`

To see what our JSON object looks like, go back to the terminal or command prompt shell and determine the name that shall follow `entity` in our double curly brackets.

Your columns table should eventually look like this:
``` HTML
<bz-table  tabledata="events" global-search="false" show-pagination="true">
    <bz-column title="Location" sort="venue.city">
        <span>{{entity.venue.city}}, {{entity.venue.country}}</span>
    </bz-column>
    <bz-column title="Date" sort="date">
        <span>{{entity.datetime | date: 'short'}}</span>
    </bz-column>
    <bz-column title="Venue Name">
        <span>{{entity.venue.name}}</span>
    </bz-column>
    <bz-column title="Tickets">
        <span><a ng-href="{{entity.url}}" target="_blank"><i class="fa fa-ticket" aria-hidden="true"></i></a></span>
    </bz-column>
</bz-table>
```
Save the changes and refresh the browser. You should now see data on you `<bz-table>`.

_Note:_ We are using Angular's [date formatting](https://docs.angularjs.org/api/ng/filter/date) for the date and Font Awesome to produce our [ticket icon](http://fontawesome.io/icon/ticket/).

Next, we'll add an input for the artist to search by.

Continue to [Part 5](https://github.com/aaronbretz/brazos-open-lab/wiki/Part-4).