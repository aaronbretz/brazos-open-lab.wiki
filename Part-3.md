# Get data from script

#### `<bz-service-call-boundary-event>`

In order to populate our table with dynamic data, we're going to need to run a script. We will invoke this script using `<bz-service-call-boundary-event>` inside our `<bz-broker-def>` tag.

We'll first do this by point running the test.groovy script.

``` HTML
<bz-broker-def instance-id="0" task-id="0" >
    <bz-service-call-boundary-event output="events" script="test.groovy"></bz-service-call-boundary-event>
</bz-broker-def>
```

Here is the test.groovy script for your reference (you don't need to do anything with this, it's already provided). The script will make a call to [bandsintown.com](https://news.bandsintown.com/home), searching for Gary Clark Jr and return a JSON object for his upcoming events.

``` Groovy
import groovy.json.JsonSlurper

def jsonSlurper = new JsonSlurper();
def output = jsonSlurper.parseText( new URL("https://rest.bandsintown.com/artists/gary%20clark%20jr/events?app_id=drivenLab").getText());
println(output);
return output;
```

Make sure to save all changes and refresh your index.html file in the browser.

#### Ooops!
Looks like we're missing something here. 

If you look at your terminal or command prompt shell, you can see our that we did get a response in JSON format for our request. However, the data is not binding to the columns. This is because we have not yet defined these bindings.

Continue to [Part 4](https://github.com/aaronbretz/brazos-open-lab/wiki/Part-4).