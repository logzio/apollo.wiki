## /deployable-version
Deployable Version is Apollo's unit for deployment.  
When creating a deployable version, one should supply a json in this format:
```
{
  "git_commit_sha": "..",
  "github_repository_url": "..",
  "service_id": "."
}
```
Where the git_commit_sha should be the same as the image it is tagged in (see Image Name Convention page).  
github_repository_url should be the URL of the base repo (where we can find the commit).  
And the service_id is an FK to the service table, so we can know which commit is allowed on which service.
  
Apollo will then use its GitHub credentials to get the message, URL, date, committer name and avatar of the respected commit.  
  
After a deployable version is set, you can select it in the "New Deployment" menu in the UI.  
Please notice, that POST to this API endpoint is open to the world, without authentication (GET uses the regular Logged-in restriction).