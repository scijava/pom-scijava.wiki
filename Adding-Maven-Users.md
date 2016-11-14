Adding a new user to the [ImageJ Maven repository](http://imagej.net/ImageJ_Maven_repository) allows them to do useful functions like use the [release-version.sh](https://github.com/scijava/scijava-scripts/blob/aab7cfe805638efc25615fdd7c78cedaae3c7197/release-version.sh) script. There are two phases to this process: the first by an admin of [maven.imagej.net](http://maven.imagej.net) and a second by the user.

## Admin tasks ##

  1. Log in to [maven.imagej.net](http://maven.imagej.net)
  2. Expand the `Security` tab on the left, and select the [Users page](http://maven.imagej.net/index.html#security-users).
  3. Click the `Add` button and select `Nexus User`.
  4. Enter all required information and a temporary password.
  5. Add the roles: `Nexus Developer Role`, `Nexus Deployment Role`, `Repo: All Repositories (Full Control)`
  6. Notify the user of their account id and password.

## User tasks ##

  1. Log in and change their password on the [user summary page](http://maven.imagej.net/index.html#profile;Summary).
  2. Add their credentials to their local `~/.m2/settings.xml` and `~/.m2/settings-security.xml` as [described by sonatype]( http://books.sonatype.com/mvnref-book/reference/appendix-settings-sect-details.html#appendix-settings-sect-encrypting-passwords)



### settings.xml template ###

```
<?xml version="1.0"?>
<settings>
<!--
Credentials for artifact deployment; see:
http://www.sonatype.com/books/mvnref-book/reference/appendix-settings-sect-details.html#appendix-settings-sect-encrypting-passwords
-->
  <servers>
    <server>
      <id>imagej.releases</id>
      <username>myname</username>
      <password>
        {HFfDewfQAMpECQ4a2p4025qZsIPwnG93fic2nRJakvFnO6mdWk6nVAq7tRUFYsD7K7f6YNYj1uZVXzj9xJMNCJLI}
      </password>
    </server>
    <server>
      <id>imagej.snapshots</id>
      <username>myname</username>
      <password> 
        {HFfDewfQAMpECQ4a2p4025qZsIPwnG93fic2nRJakvFnO6mdWk6nVAq7tRUFYsD7K7f6YNYj1uZVXzj9xJMNCJLI} 
      </password>
    </server>
  </servers>
</settings>
```

### settings-security.xml template ###
```
<settingsSecurity>
  <master>{LWBPbaVDX3JMcZhCECEFtQ7SUuXZI65QtrymTfZnHhK7hWXM5KpBaWS37symNci9}</master>
</settingsSecurity>
```
