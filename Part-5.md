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

Now add an input to the `<bz-service-call-boundary-event>` so that our boundary event looks like this:
``` HTML
<bz-broker-def instance-id="0" task-id="0" >
  <bz-service-call-boundary-event output="events" script="getEvents.groovy" name="getEvents" input="data.bandName"></bz-service-call-boundary-event>
</bz-broker-def>
```

By adding an input, this will wait to call the boundary event until a change to the input of `"data.bandName"` is detected. 

Go to your getEvents.groovy file and add the following line to line #2:
``` Groovy
println(input)
```

Save the changed files and refresh index.html in the browser.

There should be no data displayed, but go ahead and type something into the Artist Name input field and tab off. You should see the same data for Gary Clark Jr. displayed now. Check the terminal or command prompt and check that your input string was printed here.

Update the web request by replacing the hard coded 'gary%20clark%20jr' with our var `input`(string var) inside getEvents.groovy. You should end up with the following:
``` Groovy
import groovy.json.JsonSlurper

def jsonSlurper = new JsonSlurper();
def output = jsonSlurper.parseText( new URL("https://rest.bandsintown.com/artists/"+input+"/events?app_id=drivenLab").getText())
println(output);
return output;
```

Save and return to index.hmtl, first refreshing, then typing a current band touring (ex: Foo Fighters) and tab off.

You should now be able to search for any band and see the results. Next, we will only search on a button click.

Go to [Part 6](https://github.com/aaronbretz/brazos-open-lab/wiki/Part-5).