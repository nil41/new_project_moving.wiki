GAE for flipkart and azamon (2 sites) as a service:-

1. install SDK
2. install gcloud
3. install dev_appserver.py  (to test app engine locally on ubuntu)

create 2 folders       1.amazon   2.flipkart

for flipkart:-
goto flipkart folder
create 2 files 1. aap.yaml   2.main.py 

-----app.yaml-----------
runtime: python27
api_version: 1
threadsafe: true
service: flipkart       //name of application

handlers:
- url: /.*
  script: main.app
-------------------------
-------main.py-----------
import webapp2

class MainPage(webapp2.RequestHandler):
    def get(self):
        self.response.headers['Content-Type'] = 'text/plain'
        self.response.write('Flipkart')


app = webapp2.WSGIApplication([
    ('/', MainPage),
], debug=True)
-------------------------
to test this locally (goto flipkart folder):-
#/home/nileshk/google-cloud-sdk/bin/dev_appserver.py app.yaml

localhost:8080

it will show flipkart

=====================================================================
to deploy on App Engine:-

#gcloud init
 select account, project, region

**App engine in project should be enabled**
(goto flipkart folder)

#gcloud app deploy --project=projectname-id --version=dev

check and confirm output->

descriptor:      [/home/nileshk/my_app_engine_demo/flipkart/app.yaml]
source:          [/home/nileshk/my_app_engine_demo/flipkart]
target project:  [project001-176710]
target service:  [flipkart]
target version:  [dev]
target url:      [https://flipkart-dot-project001-176710.appspot.com]

then goto project and check for services, flipkart will shows in service.

###############################################################################
do same for amazon.
###############################################################################