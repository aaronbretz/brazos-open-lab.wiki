# Get data from script

#### `<bz-service-call-boundary-event>`

In order to populate our table with dynamic data, we're going to need to run a script. We will invoke this script using `<bz-service-call-boundary-event>` inside our `<bz-broker-def>` tag.

We'll first do this by point running the test.groovy script, which is provided in the /src/main/resources folder. 

``` HTML
<bz-broker-def instance-id="0" task-id="0" >
    <bz-service-call-boundary-event output="events" script="test.groovy"></bz-service-call-boundary-event>
</bz-broker-def>
```
However, if you open the test.groovy file in your text editor, you can see this data isn't dynamic at all.

Create a new file in the /src/main/resources directory called getEvents.groovy and add the following code:
#
``` Groovy
import groovy.json.JsonSlurper

def jsonSlurper = new JsonSlurper();
def output = jsonSlurper.parseText( new URL("https://rest.bandsintown.com/artists/gary%20clark%20jr/events?app_id=drivenLab").getText());
println(output);
return output;
```

This will simply return a list JSON objects to our calling boundary event for all upcoming events for the artist Gary Clark Junior.

Make sure to save all changes and refresh your index.html file in the browser.

#### Ooops!
Looks like we're missing something here. 

If you look at your terminal or command prompt shell, you can see our that we did get a response in JSON format for our request. However, the data is not binding to the columns. This is because we have not yet defined these bindings.

Continue to [Part 4](https://github.com/aaronbretz/brazos-open-lab/wiki/Part-4).