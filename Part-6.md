#### `<bz-button>`
Add a button to our row with `<bz-input>`, which should look like the follwing:
``` HTML
<bz-row>
    <bz-col width="4">
        <bz-input label="Artist Name" ng-model="data.bandName">
        </bz-input>
    </bz-col>
    <bz-col width="2">
        <bz-button label="Search" bz-execute-service-script="getEvents(data.bandName)"></bz-button>
    </bz-col>
</bz-row>
```

This button will have a label of 'Search' and will execute the service script defined as `getEvents` in our `<bz-service-call-boundary-event>` and provide the input `data.bandName`, the bound item to our input.

Lastly, update the `<bz-service-call-boundary-event>` to include this configuration `execute-on-call="true"`. The result is the following:
``` HTML
<bz-broker-def instance-id="0" task-id="0" >
  <bz-service-call-boundary-event output="events" script="getEvents.groovy" name="getEvents" execute-on-call="true"></bz-service-call-boundary-event>
</bz-broker-def>
```

Save, refresh your index.html in the browser, and test your screen by typing a band name and clicking Search.

Go ahead and pat yourself on the back for completing this demo!