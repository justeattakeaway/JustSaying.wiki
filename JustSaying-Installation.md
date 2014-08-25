To get Just saying, you can
* Install it from [Nuget](https://www.nuget.org/packages/JustSaying/)
* Fork it from [Github](https://github.com/justeat/JustSaying)

## Credentials
JustSaying supports [IAM Roles](http://aws.amazon.com/iam/), therefore, you can deploy your application to an EC2 instance without having to manage credentials directly. However, on any machine other than EC2 you will need to provide AWS credentials in one of following ways:
* Add _AWS_ACCESS_KEY_ and _AWS_SECRET_KEY_ to the environment variables
* Add _AWS_ACCESS_KEY_ and _AWS_SECRET_KEY_ to your App.Config or Web.Config
<pre>
<configuration>
  <appSettings>
    <add key="AWSAccessKey" value="****"/>
    <add key="AWSSecretKey" value="********"/>
  </appSettings>
</configuration>
</pre>
* Specific [Credential Profile](http://docs.aws.amazon.com/AWSSdkDocsNET/latest/DeveloperGuide/net-dg-config-creds.html#net-dg-config-creds-assign)
<pre>
<configuration>
  <appSettings>
    <add key="AWSProfileName" value="development"/>
  </appSettings>
</configuration>
</pre>

## Compiling in Visual Studio
We have compiled and tested JustSaying using Visual Studio 2013 and .Net 4.0. If you're experiencing problems trying to compile or run JustSaying using other version of Visual Studio then please report an issue.