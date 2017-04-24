Apollo has a bit complexed, yet comprehensive permission model.  
Each user should be in zero or more deployment_group. (using the deployment_user_group table)  
Each deployment_group have zero or more deployment_permissions. (using the deployment_group_permissions table)  
  
Permission is described as such:  
name (Description of the permission)  
service_id  
environment_id  
permission_type (ALLOW/DENY)  
  
Each permission can be a broad type, or specific.  
Permission will consider broad if either one of service_id or environment_id is NULL (can't be both).  
For example, setting environment_id = 1, service_id = NULL, permission_type = ALLOW will grant permissions to all of environment 1, regarless of the service.  
  
The order of permissions calculation is using this method (in the case of conflicting permissions):  
Broad allow -> Broad deny -> Specific allow -> Specific deny  
  
Example:  
Let say I have 1 environment, and 2 services.  
Setting 2 permissions object as such:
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
