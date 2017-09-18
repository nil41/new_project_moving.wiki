Directory structure:-

-Each version of a Python service is defined in an app.yaml file.
-The YAML file usually takes the same name as the service it defines, but this is not required. If you are deploying several versions of a service, you can create multiple yaml files in the same directory, one for each version.

-The app.yaml configuration file defines the scaling type and the CPU, disk, and memory resources for a specific version of a service.

-Typically, you create a directory for each service, which contains the service's YAML files and associated source code. Optional application-level configuration files (dispatch.yaml, index.yaml and cron.yaml) are included in the top level app directory. 
----------

The default service:-

-Every application has a single default service. The default service is identified in the app.yaml with the setting service: default.

-Important: The app.yaml file must be located in your application's root directory.

service: service_name   in app.yaml file 
================================================

-services also called modules.

-Google App Engine project can consist of one or more services. When you created an App Engine, it comes with a default service named default. You can add additional services to the application where each service have the following characteristics:

-Code Isolation: each service’s code is independent
-Shared Data: Datastore and Memcache are shared between services, however namespaces can be used -to isolate data selectively.
-Separate logs for each service and version
-Each service can have different runtime (Python, Go, Java, etc.)
-Each service can have different performance (CPU & RAM) and scaling settings
-Each service can have multiple versions

HOW TO CREATE NEW SERVICE:-
Ref:- https://code.luasoftware.com/tutorials/google-app-engine/how-to-create-and-deploy-app-engine-service/

https://cloud.google.com/appengine/docs/standard/python/an-overview-of-app-engine

