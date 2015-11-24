# API Design


## Directory and Files in Project

The api files will write in src/main/java/com/oci/api/
The files includes:Authorize, Chain, Attachement, and so on.

With snow's REST API support, we will set annotation like @WebGet("/v1/authorize"), @WebGet("/v1/chain.list"), @WebGet("/v1/chain"), etc.

## Token, Cookie and Valid Date

Token is the client's unique identification, it use token to access the apis.
The http request will not use cookie, so the valid date will controlled by server.

The method:

When the client call our api(except authorize), server will modify it's validEndDate and utime. and server will check the validEndDate every time.

pretreatment code in web/AppAuthService-authRequest:

```java
if(wrt == WebRequestType.WEB_REST && path.startsWith("/v1/")){
    // TODO: api auth pretreatment
    // 1. get user info by token
    // 2. check valid date in session
    // 3. modify valid date in session
}
```

## DataBase Design

We will use user and tenantUser's table to make authorize data.
Api user is a normal user with the apiuser license type.

So, table tenantuser's role column need add one license type, it is apiuser.

## Test Design

use gulp and gulp-mocha, We can test the api through http server.
The tests code will write in src/test/node/. test.js is the global file. and other files use mocha's syntax is test case file. 

### Test code like this
``` javascript
var should = require('should');
var request = require("request")
describe('Authorize', function() {
    describe('#Login()', function () {
        it('it should login success and return a token', function (done) {
            var url = "http://localhost:8080/v1/authorize?username=yusk013@126.com&pwd=yu820421";
            request.get(url, function (err, res, body) {
                should.ifError(err);
                should(body).be.a.String();
                body = JSON.parse(body);
                should(body).be.a.json;
                should(body.success).ok();
                done();
            });
        });

        it("it should login fail with inactive user even admin", function (done) {
            var url = "http://localhost:8080/v1/authorize?username=admin&pwd=welcome";
            request.get(url, function (err, res, body) {
                should.ifError(err);
                should(body).be.a.String();
                body = JSON.parse(body);
                should(body).be.a.json;
                should(body.success).false();

                done();
            });
        })
    });
});
```

### The gulpfile.js need add a task like this

``` javascript
const mocha = require('gulp-mocha');
gulp.task('test', function () {
    return gulp.src("src/test/node/test.js", {read:false})
            .pipe(mocha({reporter:'Spec'}));
});
```

### The test method:

1. start jetty server
2. run ```gulp test```
