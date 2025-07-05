for correct operations of this framework netbox will need some custom value adding to default fields as well as custom validators in place do that mandatory is captured to allow the framework to operate without unexpected errors.


inside the netbox folder we have operational folder holding include documents that are to be concsatinated together to produce a netbox customisation that then loaded into the main netbox configuration yml file.

Directory
* custom_values this holds all the includes by itemised field includes.
* custom_validation this hold all the custom classes and then the itemised includes for where they are used in the framework.


please check the files and add any other customisation you many require to these folders.


creating the custom value map

cat custom_values/* >> custom_values


creating the custom validations

cat custom_validations /* >> custom_validations
