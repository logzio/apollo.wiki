Apollo has a bit complex, yet comprehensive, permission model.  
Each user should be in zero or more deployment_group. (using the deployment_user_group table)  
Each deployment_group has zero or more deployment_permissions. (using the deployment_group_permissions table)  
  
A Permission is described as such:  
name (Description of the permission)  
service_id  
environment_id  
permission_type (ALLOW/DENY)  
  
Each Permission can be a broad type, or specific.  
A Permission will consider broad if either one of service_id or environment_id is NULL (can't be both).  
For example, setting environment_id = 1, service_id = NULL, permission_type = ALLOW will grant permissions to all of environment 1, regarless of the service.  
  
The order in which permissions are calculated uses this method (in case of conflicting permissions):  
Broad allow -> Broad deny -> Specific allow -> Specific deny  
  
Example:  
Let's say I have one environment, and two services.  
Setting two permissions objects as such:
```
name "All of environment 1"
service_id NULL
environment_id 1 
permission_type ALLOW

name "Deny service 2"
service_id 2
environment_id 1 
permission_type DENY
```
Will grant permissions to service 1 on environment 1, but deny service 2 on environment 1.  
