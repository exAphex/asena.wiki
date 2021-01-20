# Steps
1. [Create new target system](#create-new-target-system)
2. [Edit target system](#edit-target-system)
3. [Setup connection properties](#setup-connection-properties)
4. [Set read mappings](#set-read-mappings)
5. [Set write mappings](#set-write-mappings)
6. [Activate system](#activate-system)

# Create new target system
1. Navigate to _Systems_ and click on _Add System_ icon:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/1_create.png" width="600"/><br>
2. Fill in the following information:
- Select a system type
- Provide a name (must be unique)
- Provide a description of the system (optional)    
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/2_createsystem.png" width="300"/><br>
3. Save.

# Edit target system
1. Navigate to _Systems_ and click on the _Edit System_ icon:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/3_editsystem.png" width="600"/><br>
2. You can edit the description and activate/deactivate the target system:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/4_systemoverview.png" width="600"/><br>

# Setup connection properties
Depending on the target system type, you will need to set properties like connection details or communication user details. Asena will provide you a standard set of properties. A detailed documentation about the specific properties can be found on the [connectors wiki page](https://github.com/exAphex/asena/wiki/Connectors).

1. Open the target system overview like described in the last step and choose _Connection properties_:
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/5_connectionproperties.png" width="600"/><br>

2. You can edit/add/delete a connection property clicking on the plus/penicl/bin icon.  
3. In the following dialog you can customize the connection parameter:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/6_editconnectionproperty.png" width="300"/><br>

# Set read mappings
For reading entities from remote systems you will need to provide a mapping of the target system attributes to the SCIM schema. Asena will provide you a set of pre-set mappings depending on the selected system type. You can customize the attributes to your needs. Setting a transformation in the read mapping take the attribute of the target system and execute the transformation on it before mapping it to the SCIM attribute. This step is explained [here]().

1. Open the target system overview and choose _Read mappings_:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/7_readmapping.png" width="600"/><br>

2. Either create a new mapping (plus icon), edit an existing mapping (pencil icon) or delete one (bin icon).  
3. On creation or on edit the following fields can be set:  
* Source attribute is the attribute of the target system. Asena will provide you a set of attributes, but you can extend it depending on the functionality of the connector.
* Destination attribute is the SCIM attribute to whom the source attribute will be mapped into.
* Transformation script can be used to modify the source attribute before being mapped.  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/8_editreadmapping.png" width="300"/><br>

4. Save.

# Set write mappings
When writing entities to a target system you will need to provide a mapping of the SCIM attributes to the target system attributes. Asena will provide you a set of pre-set mappings. You can customize the attributes to your needs. Setting a transformation in the write mapping will take the SCIM attribute and execute the transformation before mapping it to the remote system attribute. This step is explained [here]().

1. Open the target system overview and choose _Write mappings_:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/9_writemapping.png" width="600"/><br>

2. Either create a new mapping (plus icon), edit an existing mapping (pencil icon) or delete one (bin icon).  
3. On creation or on edit the following fields can be set:  
* Source attribute is the SCIM attribute. 
* Destination attribute is the target system attribute to whom the source attribute will be mapped into. Asena will provide you a set of attributes, but you can extend it depending on the functionality of the connector.
* Transformation script can be used to modify the source attribute before being mapped.  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/10_editwritemapping.png" width="300"/><br>

4. Save.

# Activate system
To activate the SCIM Gateway to the target system, activate the system:  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/2_connecttargetsystem/11_activate.png" width="600"/><br>
Asena will provide you a SCIM endpoint and the user details for accessing it with basic auth.

Deactivated target systems will always send back a 403 Forbidden on the endpoint!
