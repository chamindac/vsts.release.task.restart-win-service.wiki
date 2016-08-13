Welcome to the vsts.release.task.restart-win-service wiki!
Release task that enable you to restart windows service with all the dependant services.

The release agent should run with an administrative user, in order to run this task. Task requires one mandatory parameter Service Name. For this parameter Service Name or Service Display name can be provided.

If release agent is running with user such as NetworService, error could occur. For example restarting w3svc could fail with "Service 'World Wide Web Publishing Service (w3svc)' cannot be stopped due to the following error: Cannot open w3svc service on computer '.'".

Once run it will stop all dependent services that are running currently, and restart the main service, then start the dependent services stopped earlier. The dependent services that were not running when the restart request made, will not be started, so that the system services state will remain same after restart service script run.

Please check the [Get started](http://chamindac.blogspot.com/2016/08/restart-widows-servicesvststfs-release.html)