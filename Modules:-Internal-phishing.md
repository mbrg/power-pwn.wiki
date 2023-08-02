# Description

Set up an internal phishing application on a Microsoft-owned domains which will automatically authenticate as users browse to your link.

This capability was first presented at a DEFCON30 talk titled [Low Code High Risk - Enterprise Domination via Low Code Abuse](https://forum.defcon.org/node/242003):

[![DEF CON 30 - Michael Bargury - Low Code High Risk - Enterprise Domination via Low Code Abuse](https://img.youtube.com/vi/D3A62Rzozq4/0.jpg)](https://www.youtube.com/watch?v=D3A62Rzozq4&t=1474s)

# Usage

## powerpwn cli
* Install application by running

      `powerpwn phishing install-app -t {tenant-id} -e {environment-id} --input {path to application package zip} -n {application name}`
* Get application id and application run url from cmd
      
![image](https://github.com/mbrg/power-pwn/assets/84773754/bcb3561a-9e43-4a82-998f-6766181a3da1)
* Share application with org by running

      `powerpwn phishing share-app -t {tenant-id} -e {environment-id} -a {app id}`

## Python library
```python
from powerpwn.powerphishing.app_installer import AppInstaller

app_installer = AppInstaller(token = "") # access token to powerapps
app_installer.install_app(path_to_zip_file = "", app_display_name = "", env_id = "")
app_installer.share_app_with_org(app_id = "", environment_id = "", tenant_id = "")

```
<br><br>
Caveat:<br>
Applications with related resources are still not supported