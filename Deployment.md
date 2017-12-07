Deploy Notes

* Deploy script depends on `jq` and `awscli`: `sudo apt-get install jq awscli`
* Set your AWS credentials with an env var: `export AWS_PROFILE=wheredoivote`
* You can check your AWS authentication using `aws iam get-user` before attempting a deploy