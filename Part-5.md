# Adding an input

#### `<bz-input>`
Add the following code inside the `<bz-template>`, right above the `<bz-table>`:
``` HTML
<bz-row>
    <bz-col width="4">
        <bz-input label="Artist Name" ng-model="data.bandName">
        </bz-input>
    </bz-col>
</bz-row>
```

Now add an input to the `<bz-service-call-boundary-event>` so that our boundary event looks like this:
``` HTML
<bz-broker-def instance-id="0" task-id="0" >
  <bz-service-call-boundary-event output="events" script="getEvents.groovy" name="getEvents" input="data.bandName"></bz-service-call-boundary-event>
</bz-broker-def>
```

By adding an input, this will wait to call the boundary event until a change to the input of `"data.bandName"` is detected. 


Save the changed files and refresh index.html in the browser.

There should be no data displayed, so go ahead and type an artitst into the Artist Name input field and tab off. You should now see the same data for the band you entered (provided that they are currently touring). You terminal shell should contain the output of the request, so if you get no results, verify that nothing was returned to the terminal. Alternatively, search 'Foo Fighters' and you should see some data.

Next, we will only search on a button click.

Go to [Part 6](https://github.com/aaronbretz/brazos-open-lab/wiki/Part-6).