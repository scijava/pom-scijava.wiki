In general, this is the best documentation how to generate the keys and publish them on the keyserver:

http://central.sonatype.org/pages/working-with-pgp-signatures.html

However, in our particular case, we want to deploy these artifacts via Jenkins eventually. Therefore, we need a way
to sign the artifacts non-interactively which means that

- We need a key on the Jenkins server in "kind of" plaintext ("kind of" because it's encrypted, but the decryption key also needs to be accessible to Jenkins)

- Thus it is better to add a GPG *subkey* that can only sign things, not encrypt things, to contain the damage should the key become compromised at some stage.

NB: unfortunately, the pgp-maven-plugin is not okay for our use case: it produces signature files with unhelpful file names, and it cannot handle RSA (sign-only) keys (because it uses BouncyCastle for signing and that library can only sign using DSA (sign-only) keys). See:

        https://github.com/kohsuke/pgp-maven-plugin/pull/1

# Steps to add a user to the Jenkins job for deploying to OSS Sonatype #

## Create gpg key ##

Generate the base key.
Choose type "(3) DSA (sign only)" with a bit size of 1024. You will also be asked for for your name, e-mail address, an optional comment and a passphrase:

        gpg --gen-key

Find the key ID:

        gpg --list-keys

(the key id is the text between "pub 1024D/" and the date)

Send the key:

        gpg --keyserver hkp://pool.sks-keyservers.net --send-keys <key-id>

Generate a subkey that is only valid for signing:

        gpg --edit-key <email-address> addkey save

Choose type "(4) RSA (sign only)" with a bit size of 4096.

Then send the new key:

        gpg --keyserver hkp://pool.sks-keyservers.net --send-keys <subkey-id>

where the <subkey-id> is the one GPG output at the end of the "addkey" command.

## Expose gpg key to jenkins ##

This step must be performed by someone with sudo rights on the Jenkins server.

After logging into the Jenkins server as `jenkins`, call

        ~/bin/copy-gpg-key-for-signing.sh <user@ssh-host> <subkey-id> <email>

where user@ssh-host refers to the machine on which you generated the secret subkey (NB if the subkey was generated ON dev, you can uncomment a few lines in the script to cd to the appropriate user directory). 

The script will ssh into your machine, ask GPG to export the subkey (and only that), import it into a separate GPG for exclusive use to deploy to OSS Sonatype by Jenkins, ask you to provide the original pass phrase, and then the new passphrase (3 times, so it can store things into a local 0400-permission file).

Finally you will also need to populate an appropriately named settings.xml (which the script asks you to edit/create).
See other settings.xml's in the jenkins user's ~/.mvn.gnupg/

#### Manually importing a key ####

You can verify a key was exposed properly by grepping the ~/.mvn.gnupg/pubring.gpg and ~/.mvn.gnupg/secring.gpg for the user's name. If it is not found after running the above script, the keys can be manually imported as follows:

As user:

1. `gpg --export -a "User name" > $HOME/public.key`
2. `gpg --export-secret-key -a "User name" > $HOME/private.key`

As Jenkins:

1. `export GNUPGHOME=$HOME/.mvn.gnupg`
2. `gpg --import /home/<user>/public.key`
3. `gpg --allow-secret-key-import --import /home/<user>/private.key`

Alternatively you should be able to pass the output of the export commands as input to the import commands.

### Deploying to Sonatype ###

The preceding steps will make it possible for a user to deploy to maven.imagej.net. Deploying to OSS Sonatype has additional requirements.

First, the user will have to create an account on issues.sonatype.org

Then, one of the existing admins needs to request adding the new user as an admin to the appropriate project(s). See the [OSS Sonatype](OSS Sonatype) page for links to each project's ticket.

Finally, the user will need to find their user token:

- log into oss.sonatype.org
- click on their user name in the upper right corner
- click on "Profile"
- click on the combo box that says "Summary" and selecting "User Token"
- click "Access User Token"
- enter OSS Sonatype password one more time when prompted
- copy and paste the resulting <server> section to someone with sudo rights on dev.

This <server> block can then be added to the user's settings.xml, with the serverId = sonatype-nexus-releases.

## Add user to e-mail map ##

Whatever e-mail address is used in creating the GPG key, and Git authorship, should be added to the [git-info-for-jenkins-job.groovy](https://github.com/scijava/scijava-scripts/blob/12caebe43bfa4fecbc9978720de91ee9ab490df8/git-info-for-jenkins-job.groovy#L21-26) script's e-mail map section. This will allow proper git author attribution.

# GPG signing via Maven #

In order to set up GPG signing of Maven artifacts by the Maven Jenkins node, a `mvn` wrapper was placed into `~jenkins-maven/.mvn.gnupg`. This wrapper sets the necessary GPG credentials. In order to give the wrapper precedence, `.mvn.gnupg` is prepended on the PATH.