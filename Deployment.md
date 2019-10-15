Deploy Notes

* Deploy script depends on `jq` and `awscli`: `sudo apt-get install jq awscli`
* Set your AWS credentials with an env var: `export AWS_PROFILE=wheredoivote`
* You can check your AWS authentication using `aws iam get-user` before attempting a deploy
* Set the production API key in an env var `REACT_APP_API_KEY` (if you put this in a `.env.production` file, it will be picked up automatically)

TODO: automate this process and have Travis CI run it on a successful commit to master.