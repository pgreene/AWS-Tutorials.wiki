## OS X
**Pre-requisites**
* Ensure xcode, ports or homebrew are installed 
* Ensure python is installed
* Ensure java is installed: http://support.apple.com/kb/dl1572

## AWS CLI
Amazon has created an all in one cli tool which is much more simple than before.
Always reference: http://docs.aws.amazon.com/cli/latest/userguide/installing.html for updated installation instructions.
http://aws.amazon.com/cli/

```bash
sudo easy_install pip
sudo pip install awscli
```
The above pip install awscli cmd can be replaced with:
```bash
pip install --upgrade --user awscli
```
Ensure you have an ~/.awssecret file with your aws access key id and password in it (Obviously don't share your keys on public sites such as this!);
```bash
AWSAccessKeyId=BLAHBLAHBLAH
AWSSecretKey=BLIPPITYBLAHBLAHBLOPBOOPITYBLOP
```
Ensure you have a ~/.profile file with your environment variables set correctly (you can safely ignore mac ports related input since that is done automatically when you install mac ports):
```bash
# MacPorts Installer addition on 2013-01-02_at_16:06:38: adding an appropriate PATH variable for use with MacPorts.

export PATH=/opt/local/bin:/opt/local/sbin:$PATH
export JAVA_HOME=/Library/Java/Home

# AWS CLI TOOLS

# home
export AWS_CREDENTIAL_FILE=/Users/pgreene/.awssecret
export AWS_DEFAULT_REGION=us-east-1

# MacPorts Installer addition on 2013-10-28_at_12:11:23: adding an appropriate PATH variable for use with MacPorts.
export PATH=/opt/local/bin:/opt/local/sbin:$PATH
# Finished adapting your PATH environment variable for use with MacPorts.
```
AWS Recommended Credential Storage
```bash
aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

To use via command line:
```bash
export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
export AWS_DEFAULT_REGION=us-west-2
```
Or store the above export lines in ```~/.profile```