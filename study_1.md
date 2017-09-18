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
===========================================================================================