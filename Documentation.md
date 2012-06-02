The Launch Folder App is 

# How to use it

# Configuration

The following parameters can be specified in the configuration for this app:

* **entity_types** is the list of Shotgun entity types where this tank action should be visible on the Actions
  menu. This is an optional parameter and will default to *Sequence,Shot,Asset,Task* if not specified.

* **deny_permissions** is an optional parameter which lets you limit the visibility of this app. If you for
  example put in `[Artist]` as the value for this parameter, any user belonging to the shotgun permissions 
  group Artist will not be able to see or execute the App.   
    
* **deny_platforms** is an optional parameter which lets you turn off this app on certain platforms. If you don't want to show the launch folder 
    
    deny_platforms:
        type: list
        values: {type: str}
        allows_empty: True
