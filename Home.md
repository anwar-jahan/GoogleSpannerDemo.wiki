Welcome to the GoogleSpannerDemo wiki!
## http://localhost:8080/h2/

## http://localhost:8080/actuator/health

### @CrossOrigin(origins = "http://localhost:9000")

### hello.js

$(document).ready(function() {
    $.ajax({
        url: "http://localhost:8080/greeting"
    }).then(function(data, status, jqxhr) {
       $('.greeting-id').append(data.id);
       $('.greeting-content').append(data.content);
       console.log(jqxhr);
    });
});

###  <p class="greeting-id">The ID is </p>
### <p class="greeting-content">The content is </p>
