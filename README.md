My rest.yaml and rest_command.yaml files I use to send and receive data from the Grant Aeron wifi access unit

also two lines to be added to the configuration.yaml file to allow the other two files to be used.

In the files you would need to change the IP address to that of your wifi unit. as far as I know all devices have the admin/admin user password set. probably not over secure.

Rest commands also use some numerical helpers to supply the data they are sending. i.e input_number.hp_shift_comfort these would need creating before use in the helpers section of HA.

