Apollo uses a configuration file to get all of its resources.
The file is in hocon format and should reside in the resources section when compiling. (Future: should be moved out of course)
Configuration name should be "application.conf"

Configuration example:
```hocon
apollo {
  db {  # Self explenatory
    port = 3306
    host = "..."
    user = "apollo"
    password = "..."
    schema = "apollo"
  }

  api {
    listen = "0.0.0.0"  # Where should apollo backend listen
    port = 8081  # And on which port
    secret = "SuperTestingSecret"  # Secret to encrypt websessions with
  }

  kubernetes {
    monitoringFrequencySeconds = 5  # Once every how many seconds should the kubernetes monitoring thread check what's up with the deployments
  }

  scm {
    githubLogin = ""  # Github user (in case you need private repositories access)
    githubOauthToken = ""  # Access token created in your user settings. Should have view access for private repos
  }
}
```